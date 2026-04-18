# Whacknet: UDP Vision Protocol

Whacknet is our custom, ultra-low-latency vision pipeline. It acts as the bridge between our vision coprocessor ([**Chalkydri**](https://github.com/chalkydri/chalkydri) or [**PhotonVision**](https://github.com/4533-phoenix/photonvision/)) and our Java robot code.

The protocol is designed to eliminate network jitter and prevent the Java Garbage Collector (GC) from causing lag spikes while parsing hundreds of UDP vision packets per second.

## External Resources

* [Chief Delphi](https://www.chiefdelphi.com/t/4533-phoenix-whacknet-off-rio-constrained-solve-for-apriltags-zero-allocation-udp-vision/518777) ([[Archive|SparkTap Chief Delphi Archive]])

## Protocol Evolution

Whacknet has evolved through two distinct phases, representing a shift from "optimizing the code" to "optimizing the system architecture."

### Phase 1: Native Transport (Legacy)
Originally, Whacknet was written as a custom C library and JNI glue. This version was a "technical flex" designed to solve the problem of unknown network latency:
1. **Batch Receiving:** Used the Linux-specific `recvmmsg` syscall to read up to 16 packets with a single kernel transition.
2. **Kernel Timestamps:** Extracted `SO_TIMESTAMPNS` from socket control messages (cmsgs) to get the exact nanosecond the packet hit the network card.
3. **C11 Atomics:** Used a lock-free Single-Producer Single-Consumer (SPSC) ring buffer with cache-line alignment to pass data to Java without a mutex.
While this implementation represented a significant research and development effort, the maturation of our protocol eventually rendered the native code a maintenance burden rather than a performance necessity. In light of this, we have pivoted to a Java-based implementation that prioritizes information quality over raw transport speed.

> [!NOTE]
> The original C implementation, has been archived. It serves as a reference for high-performance native networking on the RoboRIO.
[View the Legacy Native C Implementation](https://github.com/4533-phoenix/whacknet-c-archive)

#### Legacy Protocol Overview
<img width="auto" alt="Whacknet Overview" src="https://github.com/user-attachments/assets/ac53d2b1-41ec-4577-9224-b1f49db384c0" />

### Phase 2: Common-Clock Synchronization (Current)
As our coprocessor software matured, we implemented an **NTP-style Time-Sync protocol**. The coprocessor now pings the RoboRIO to calculate a clock offset, allowing it to stamp every vision packet with the **Actual FPGA capture time**.

Once the data source was providing hardware-synced timestamps, the micro-optimizations of `recvmmsg` and kernel-level timestamps became redundant. We refactored the server into pure Java, gaining 100% memory safety and simulation support while maintaining our **Zero-Allocation** performance standard.

## How the Java Server Works
The current implementation ([`Whacknet.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/lib/lowlevel/Whacknet.java)) utilizes Java NIO to achieve C-like performance:

1. **Dedicated Receiver Thread:** A high-priority background thread blocks on a `DatagramChannel.receive()` call. 
2. **Direct Memory Mapping:** Instead of standard Java objects, the server reads raw bytes into a `DirectByteBuffer`. This memory exists "off-heap," meaning it is invisible to the Garbage Collector.
3. **6-DOF Telemetry Broadcast:** To improve vision accuracy during high-speed maneuvers, Whacknet broadcasts 200Hz 6-DOF telemetry (Roll, Pitch, Yaw, and their velocities) back to the coprocessor. This allows the coprocessor to perform a **constrained PNP solve**, accounting for robot tilt and acceleration.

## The Java Flyweight Pattern
To achieve **zero memory allocation** during the match, Whacknet uses the Flyweight design pattern. We never create `new VisionObservation()` inside the hot loop.

* We instantiate a *single* `PacketView` object at startup.
* When `forEachPacket()` is called, we simply move the internal memory offset of that single `PacketView` object to point to the next struct in the direct buffer.
* We read primitives directly out of the off-heap memory (e.g., `readBuffer.getDouble(offset + 8)`).

Because we never allocate objects in the vision loop, Whacknet generates **0 bytes of garbage memory**, completely eliminating GC-induced frame drops and ensuring our vision latency remains constant from the first second of the match to the last.

## Usage in Vision Subsystem
The `VisionIOWhacknet` implementation translates these raw packets into WPILib `Pose2d` updates. Because we have the synced FPGA timestamp from the coprocessor, the `SwerveDrivePoseEstimator` can retroactively apply vision measurements to the exact moment in history the frame was captured, regardless of network or processing delays.

### Integration & Ecosystem

The transition to Whacknet V2 was driven by our development of a **custom PhotonVision fork**. By implementing an NTP-style common clock, we achieved hardware-level synchronization within the software itself, making the original C-based kernel timestamping unnecessary. This shift allowed us to move to a maintainable Java implementation while unlocking more advanced processing techniques.

Whacknet is designed as a modular system, as in, you can use the sender and receiver independently to suit your vision needs:

*   **Eliminating Pose Ambiguity (Sender):** The primary benefit of the telemetry sender is enabling **constrained PNP solving** on the coprocessor. Because camera frames are captured asynchronously, the coprocessor uses a **Hermite Spline** to precisely interpolate the gyro position and velocity at the exact microsecond the frame was captured. By providing the solver with this "known" orientation, we effectively eliminate **pose flipping** and **ghosting**. 
    *   *See the interpolation process in action here:* [Interpolation Video](https://github.com/user-attachments/assets/4d6eb175-dad8-4596-98d2-8ea98822a5f3).
*   **Stability at Range:** Even when paired with **experimental machine learning tag detectors** that can identify tags at extreme distances, the data remains reliable. While long-distance detections are usually prone to "jumping" due to low pixel resolution, the constrained solve uses the robot's known orientation to pin the measurement down, ensuring stable and usable pose updates even from across the field.
*   **Low-Overhead Ingestion (Receiver):** If you only use the receiver, you benefit from significantly lower RoboRIO CPU overhead. By performing all coordinate transformations and heavy math on the coprocessor, the RoboRIO simply ingests the final result. The zero-allocation architecture ensures that even at high packet frequencies, the vision pipeline never triggers a Garbage Collection spike.

By decoupling the transport layer from the processing logic, Whacknet focuses on **information quality**. It ensures that your vision data isn't just fast, but stable and accurate enough to be trusted during the most intense moments of a match.