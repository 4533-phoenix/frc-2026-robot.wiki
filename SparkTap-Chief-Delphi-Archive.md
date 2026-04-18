<img width="100%" alt="banner" src="https://github.com/user-attachments/assets/b9e11fc2-7c6a-4043-ad8d-6f4950330110" />

### The Motivation

As we pushed for higher-frequency odometry and more aggressive latency compensation for our 2026 robot, we hit a wall with standard telemetry polling. By the time `SparkMax` getters return a value in Java, the data is often 10–20ms old due to JNI overhead, thread blocking, and the asynchronous nature of CAN status frames. Also, with the official API, you can not tell when the can message arrived or if is fresh.

At high speeds, a 20ms delay means your robot’s "known" position is already inches away from its "actual" position.

### What is SparkTap?

`SparkTap` is a C JNI library that "taps" into the CAN bus at the HAL level. Instead of requesting data from the motor controller, we passively listen to the status frames already being broadcast and map them directly into Java memory with microsecond-precision timestamps.

<img alt="566606515-3ffb5718-8867-47b1-9b3c-c228f30c5fd0" src="https://github.com/user-attachments/assets/17a8a402-0341-4496-b57b-8e464749c9cc" />

**GitHub Repository:** https://github.com/4533-phoenix/frc-2026-robot (See `src/main/native`)
**Wiki page:** https://github.com/4533-phoenix/frc-2026-robot/wiki/SparkTap-%E2%80%90-CAN-Interception

---

### How it Works

1. **Interception:** We open a low-level `HAL_CAN_ReadStreamSession` to listen to all CAN frames in a real-time C background thread (`SCHED_RR`). This adds **zero** overhead to the CAN bus as we are simply "wiretapping" the CAN traffic (get it?).
2. **Shared Memory:** When a frame arrives, the C thread writes the data and the FPGA timestamp into a memory block using Atomics. Payload copies bypass `memcpy` entirely using raw 64-bit hardware assignments.
3. **ByteBuffer Access:** Java reads this memory block via `ByteBuffer.allocateDirect()` using `VarHandle` for atomic access. This results in **zero JNI call overhead** during your teleop or odometry loops.
4. **Time Syncing:** To align with the robot's timeline, we compute an exact $\mu s$ offset between the Linux Monotonic Clock and `HAL_GetFPGATime()` every 1,000 frames. This prevents smearing and jitter while still being lightweight and efficient.
5. **Ease of use:** To ensure the library is easy to use, we made it a sidecar to the official REV library so you can easily add/revert if with minimal code changes. You use the official REV library to configure and control the motors, you use SparkTap to read data.

---

### Real-World Results: Latency Compensation

Because we know the exact FPGA microsecond a CAN frame was received, we can extrapolate the motor's position to the *current* microsecond:

$$\text{Position}_{\text{current}} = \text{Position}_{\text{frame}} + (\text{Velocity}_{\text{frame}} \times \Delta t)$$

This allows our odometry to reflect where the robot is **now**, not where it was when the CAN frame was packed.

<img alt="566608114-0dfa7e0b-c43b-47f3-becd-8084c19ab7d9" src="https://github.com/user-attachments/assets/02ac185e-4ac9-492f-8340-4f98d505c1e1" />

---

### FAQ & Implementation

* **Is it safe?** We use `SCHED_RR` with strict yielding to ensure we don’t starve the system if the CAN bus floods.
* **Do I still need REVLib?** Yes. You still use REVLib for motor control (voltage/duty cycle). SparkTap only replaces the *reading* of telemetry.
* **What about URCL?** Our decoder logic is derived from the excellent work done by Team 6328 in [URCL](https://docs.advantagescope.org/more-features/urcl/). We’ve simply moved the interception layer into a dedicated real-time C thread to minimize Java-side latency.
* **Should I use it?** Probably not. Unless you are trying to push REV motors to their limits for odometry accuracy, then this is a critical liability that is probably unjustified.
* **How stable is it?** We ran SparkTap for 2 competitions this year (FSC Hartsville, and FSC Anderson) with 0 issues regarding stability. However, the code is heavily reliant on reverse engineered CAN message by URCL, if these change this tool is a brick.

(More coming soon)

**- Team 4533 Phoenix**