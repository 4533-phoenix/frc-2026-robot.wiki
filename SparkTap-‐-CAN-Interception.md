# SparkTap: CAN Interception

`SparkTap` is a custom C++ JNI library that bypasses the standard REVLib Java APIs to read CAN bus telemetry instantly.

## External Resources

* [Chief Delphi](https://www.chiefdelphi.com/t/4533-phoenix-sparktap-bypassing-revlib-jni-for-low-latency-telemetry-and-latency-compensation/518612) ([[Archive|SparkTap Chief Delphi Archive]])

## Why we built it
Querying a SparkMax for its position, velocity, voltage, and faults over the CAN bus normally incurs JNI overhead and thread blocking. By the time Java gets the data, it's already stale.

## Memory Layout
<img width="auto" alt="Spark Memory Layout" src="https://github.com/user-attachments/assets/3ffb5718-8867-47b1-9b3c-c228f30c5fd0" />

This is how we map the CAN bus to shared memory. Even if REV changes the internal data per frame this should largely remain untouched.

## How it works ([`sparktap.c`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/native/c/sparktap.c))
1. **HAL Stream Sessions:** We open a low-level WPILib `HAL_CAN_ReadStreamSession` to listen to all CAN frames silently in a real-time C background thread (`SCHED_RR`). We buffer up to 100 frames at a time per batch to reduce JNI/HAL kernel call overhead. Because `SCHED_RR` is a real-time policy without an infinite lockup risk, it guarantees determinism while forcing temporal limits (via yielding) to ensure the system is not starved if the CAN bus floods.
2. **Lock-Free Memory Map:** When a CAN frame arrives, the C++ thread writes the data and the exact FPGA timestamp into a `CACHE_LINE` aligned memory block using C11 Atomics (`stdatomic.h`). Memory payload copies bypass `memcpy` entirely using raw 64-bit (`uint64_t`) hardware assignments for maximum speed.
3. **Direct ByteBuffer:** Java accesses this memory block via a `ByteBuffer.allocateDirect()` using `VarHandle` for atomic reads. There is **zero JNI overhead** to read motor data. The decoder is derived from URCL.

## High-Performance Time Syncing
The CAN Bus provides `CLOCK_MONOTONIC` hardware timestamps in exactly 1-millisecond resolution, but WPILib's FPGA log reconstruction (AdvantageKit) requires microsecond (`μs`) precision perfectly aligned with the robot's timeline.
To prevent timeline smearing:
1. `sparktap.c` computes an exact microsecond `offset_us` difference between the Linux Monotonic Clock and `HAL_GetFPGATime()`.
2. This offset is only computed **once every 1,000 CAN batches** to avoid expensive repeated system kernel calls.
3. Incoming packet timestamps mathematically inherit the microsecond drift offset, perfectly placing frames onto the robot's timeline without jitter or truncation errors.

## Latency Compensation
<img width="auto" alt="Latency Compensated Position" src="https://github.com/user-attachments/assets/0dfa7e0b-c43b-47f3-becd-8084c19ab7d9" />

Because we know the exact FPGA microsecond a CAN frame was received, `MotorView.getLatencyCompensatedPosition()` extrapolates the motor's position to the *current* microsecond using its velocity and the time delta.
