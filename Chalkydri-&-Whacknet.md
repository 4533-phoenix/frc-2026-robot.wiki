# Chalkydri & Whacknet

Our vision system is split between a Rust coprocessor (**Chalkydri**) and the RoboRIO (**Whacknet**).

## The Whacknet Native Server
To handle high-throughput UDP packets without triggering the Java Garbage Collector, we wrote `whacknet.c`:
* It uses `recvmmsg` to receive up to 16 UDP packets at once.
* It extracts kernel-level network timestamps (`SO_TIMESTAMPNS`) to know exactly when the image was taken.
* It places parsed `VisionMeasurement` structs into a lock-free ring buffer.

## Zero-Allocation Java API
In `Whacknet.java`, we never create `new VisionObservation()` inside the hot loop. Instead, we use the **Flyweight Pattern**:
* `PacketView` is a single object that acts as a cursor over the direct `ByteBuffer`.
* `whacknet.forEachPacket((packet) -> ...)` moves the cursor. We read `X`, `Y`, and `Rot` directly from native memory.

## Vision Backups
If needed, we can swap out the vision pipeline with PhotonVision. We have taken and modified 4451's vision pipeline to fit inside `VisionIOPhoton.java`. There code has very clever algorithms to offload as much math as possible and provide great standard deviations and position accuracy.