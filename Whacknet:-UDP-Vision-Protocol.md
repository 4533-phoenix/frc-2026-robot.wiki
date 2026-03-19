# Whacknet: UDP Vision Protocol

Whacknet is our custom, ultra-low-latency vision pipeline. It acts as the bridge between our vision coprocessor (Originally [**Chalkydri**](https://github.com/chalkydri/chalkydri), now also [**PhotonVision**](https://github.com/4533-phoenix/photonvision/)) and our Java robot code.

To prevent the Java Garbage Collector (GC) from causing lag spikes while parsing hundreds of UDP vision packets per second, Whacknet is written heavily in C ([`whacknet.c`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/native/c/whacknet.c)) and uses Java Native Interface (JNI) with direct memory buffers. Even though our implementation is written in C, it can be easily converted to any language.

For the PhotonVision co-processor implementation, we use [4451's](https://github.com/frc4451) standard deviation math as it is reliable and simple. The implementation also does not support receiving gyro heading from the bot quite yet to improve vision accuracy. Also note that only our custom fork of PhotonVision supports Whacknet.

## Protocol Overview
<img width="1221" height="562" alt="Whacknet Overview" src="https://github.com/user-attachments/assets/ac53d2b1-41ec-4577-9224-b1f49db384c0" />

## How the Native C Server Works
Instead of reading UDP packets in Java, we spawn a `SCHED_FIFO` real-time C thread that listens on configurable port (Defaults to `7001`).
1. **Batch Receiving:** We use the Linux `recvmmsg` system call to read up to 16 UDP packets at once, drastically reducing CPU context switches.
2. **Kernel Timestamps:** We extract `SO_TIMESTAMPNS` from the socket control messages. This gives us the exact nanosecond the packet arrived at the roboRIO's network adapter, preventing network stack delays from ruining our latency compensation.
3. **Lock-Free Queue:** Packets are parsed into a `VisionMeasurement` struct and pushed into a `LockFreeQueue`. This queue uses C11 atomics (`stdatomic.h`) and cache-line padding (`__attribute__((aligned(64)))`) to safely pass data to the Java thread without ever using a mutex or locking the thread.

## The Java Flyweight Pattern ([`Whacknet.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/util/Whacknet.java))
On the Java side, we use a `ByteBuffer.allocateDirect()` to share memory with C. 

To achieve **zero memory allocation**, we use the Flyweight design pattern:
* We instantiate a *single* `PacketView` object. 
* When `forEachPacket()` is called, we simply move the internal memory offset of that single `PacketView` object to point to the next struct in the C array. 
* We read primitives directly out of the byte buffer (e.g., `buffer.getDouble(offset + 8)`).

Because we never say `new VisionObservation()` in the hot loop, Whacknet generates **0 bytes of garbage memory**, completely eliminating GC-induced frame drops.