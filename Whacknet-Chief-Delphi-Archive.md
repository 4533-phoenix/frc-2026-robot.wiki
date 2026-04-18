<img width="100%" alt="banner" src="https://github.com/user-attachments/assets/e802814a-e7b2-404e-96e1-f943a2d7882a" />

Following up on our recent post about [SparkTap (our low-latency CAN interceptor)](https://www.chiefdelphi.com/t/4533-phoenix-sparktap-bypassing-revlib-jni-for-low-latency-telemetry-and-latency-compensation/518612), we wanted to share more of our 2026 localization pipeline: **Whacknet**.

Whacknet is a zero-allocation, bi-directional UDP vision protocol that allowed us to achieve stable pose estimation by offloading Constrained Solve PNP entirely to the coprocessor.

**Robot GitHub Repository:** https://github.com/4533-phoenix/frc-2026-robot (See `frc.lib.lowlevel.Whacknet`)
**Photonvision Fork GitHub Repository:** https://github.com/4533-phoenix/photonvision
**Chalkydri GitHub Repository:** https://github.com/chalkydri/chalkydri
**Wiki Page:** https://github.com/4533-phoenix/frc-2026-robot/wiki/Whacknet-%E2%80%90-UDP-Vision-Protocol

Here is the story of how it came to be, how we tested it, and how it works under the hood.

---

### The Origin

Whacknet wasn’t originally intended for the FRC mainstream. It was made in our shop as the dedicated transport protocol for *Chalkydri*, our custom Rust vision system. We needed a transport layer that was leaner and faster than NetworkTables, aiming for absolute maximum throughput with zero garbage collection overhead on the RoboRIO.

However, as competition approached, Chalkydri stalled. We were fighting issues with ambiguity flipping and camera offsets that we simply ran out of time to fix. Rather than dropping the custom UDP protocol entirely, we pivoted. We adapted Whacknet to interface with a custom fork of PhotonVision to give our robot a lower-latency connection.

<img alt="566304489-ac53d2b1-41ec-4577-9224-b1f49db384c0" src="https://github.com/user-attachments/assets/ce7cc426-d292-4f8b-8224-3873f9b7eabd" />
<div align="center">
<i><b>Figure 1:</b> The original protocol specification diagram.</i>
</div>

### The Idea

During this transition, we had a major realization thanks to Judson from Team 4451 (huge shoutout to Judson! He also introduced us to the potential of machine learning AprilTags!).

Judson pointed out that if Whacknet was already moving data at fast and efficient speeds, we could modify it to **stream high-frequency gyro telemetry *from* the RoboRIO *to* the coprocessor.** While this was partially in place for Chalkydri, we hadn't yet refined it into a production-ready system for PhotonVision.

By continuously UDP broadcasting the robot's high-frequency FPGA timestamp, yaw, pitch, roll, and angular velocities to all connected vision coprocessors, the coprocessors could run Constrained Solve PNP locally. This completely offloaded the heavy localization math from the RoboRIO, proving that a coprocessor could handle the robot's "source of truth" for physical orientation.

To make this a reality, we couldn't just use stock PhotonVision. We had to dig into the core vision pipeline and write a custom **6DoF (Degrees of Freedom) Constrained Solver** from scratch. This custom solver takes the incoming gyro orientations and mathematically forces the pose estimation algorithms to lock in the robot's true rotation, only solving for the remaining translation axes ($X, Y, Z$).

<img alt="image" src="https://github.com/user-attachments/assets/be821c6a-68a5-450f-922e-c9cc7a5f4a50" />
<div align="center">
<i><b>Figure 2:</b> New PhotonVision UI for camera offsets.</i>
</div>

### The Tests

I didn’t have a full swerve drive at home to test this new bi-directional Constrained Solve logic. So, I used the most reliable test bench available to me, an office chair. I strapped a camera, a gyro, a RoboRIO, and a coprocessor to the chair, taped AprilTags to my TV, and moved it around in my room while streaming Whacknet data.

To accurately match the RIO's gyro timestamps with the camera's frame latency, we implemented a **Quintic Hermite Spline interpolation algorithm** on the coprocessor side. This allowed the coprocessor to "rewind" the gyro's history to the exact microsecond the camera shutter opened. The result? The pose estimation was rock-solid. Even when drastically dropping the camera resolution down to 120p, the typical ambiguity flipping completely vanished.

[![Watch the video](https://img.youtube.com/vi/pjss0m60CJ4/maxresdefault.jpg)](https://youtu.be/pjss0m60CJ4)
<div align="center">
<i><b>Figure 3:</b> The Quintic Hermite Spline "rewinding" the gyro history to the camera frame timestamp.</i>
</div>

### Shift to Java

Initially, Whacknet was written in heavily optimized C with complex JNI wrappers to map the memory into Java (similar to SparkTap). But in late March, I made the painful decision to delete all that C code and rewrite Whacknet entirely in pure Java.

Why?

1. **The performance difference was negligible:** Modern Java’s `DatagramChannel` and NIO buffers are incredibly fast at handling raw UDP sockets.

2. **Maintainability:** Removing the JNI layer made the codebase infinitely easier to maintain.

3. **Community Integration:** A pure Java solution is a simple drop-in file for any team wanting to use it, rather than requiring them to compile custom native binaries.

### How It Works

Whacknet operates as a two-way street using the **Flyweight Pattern** to achieve zero memory allocations in the hot loop:

**1. RIO $\rightarrow$ Coproc (High-Frequency Telemetry)**

Using a `Notifier` thread, the RIO broadcasts a 64-byte struct containing the FPGA timestamp, roll, pitch, yaw, and their respective velocities to the coprocessor at 200Hz.

**2. Coproc $\rightarrow$ RIO (Vision Updates)**

The coprocessor runs the Constrained Solve and sends back a 96-byte struct containing the calculated $X, Y, Z$, $Rotations$, Standard Deviations, and the FPGA timestamp of the captured frame.

**3. Zero-Allocation Processing**

On the RIO, a background receiver thread pulls these UDP packets directly into a lock-free `ByteBuffer` ring buffer. During the main 50Hz `periodic()` loop, Java reads this memory block using a single `PacketView` cursor object. We never call `new VisionObservation()`. We just move the cursor and read the primitives, meaning the Java Garbage Collector never gets triggered.

---

### Competition & Legacy

By early April, Whacknet was fully integrated into our competition bot alongside SparkTap. At our final event (FSC Anderson), we were running the **Machine Learning AprilTag pipeline** paired with the constrained solver.

One of the most powerful features we implemented was the "Graceful Fallback" logic. If the coprocessor loses the high-frequency gyro stream, the solver automatically falls back to standard multi-tag PNP, and then to single-tag PNP, ensuring we never lose localization entirely.

We also learned a hard lesson about physical offsets. No matter how good the math is, if your camera is 1cm off in CAD, your pose will drift. Because we struggled to get accurate manual offsets, I wrote a **Camera Offset Calibrator** script (`offset_finder.py`). By spinning the robot in place on an accurate field and using least-squares optimization to compare gyro changes against vision jumps, we were able to mathematically solve for the exact physical position of our cameras.

<img alt="output" src="https://github.com/user-attachments/assets/336ebc09-10e8-44e1-97c1-f0a18f963e73" />
<div align="center">
<i><b>Figure 4:</b> The red bot is with constrained solve, the green is without.</i>
</div>

---

### FAQ & Implementation

* **Are there any drawbacks?** Yes. The main drawback is the strict requirement for a high-frequency (100Hz+) field-relative gyro stream. If your odometry loop is slow or your gyro is noisy, the coprocessor's spline interpolation will generate garbage data, ruining the Constrained Solve.

* **How does the coprocessor know the camera offsets?** Because Constrained PNP runs *off-RIO*, the coprocessor must know the physical robot-to-camera offsets to correctly rotate the RIO's gyro data into the camera's frame of reference. You have two options: you can manually configure the offsets in the PhotonVision WebUI, or use our forked PhotonLib to transmit the `Transform3d` offsets from your Java code to the coprocessor at boot.

* **How do you handle match initialization and gyro seeding?** When we initialize auto, we seed the robot's pose based on our starting location. Once the RIO begins broadcasting that valid, seeded field-relative gyro data, the coprocessor automatically detects the stream and seamlessly upgrades its pipeline from standard PNP to the Constrained Solve.

* **Can this be used with YOLOTag?** During competition, we ran 2 [Rubik Pi 3's](https://www.thundercomm.com/product/rubik-pi/) with 3 global shutter [Thrifty Cams](https://www.thethriftybot.com/products/thriftycam) at 55fps full resolution (via YOLOTag) while also doing constrained solving. So yes, it does work with YOLOTag. The branch we used can be found [here](https://github.com/4533-phoenix/photonvision/tree/cracked).

* **Do I need to use the Whacknet Receiver and Transmitter together?** No, when we implemented the protocol in PhotonVision we specifically made it flexible and non-obtrusive. You can easily just use one of the parts independently from the other.

(More coming soon)

**- Team 4533 Phoenix**