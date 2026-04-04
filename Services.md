# Services

In the Phoenix architecture, we make a sharp distinction between **Subsystems** (which move hardware) and **Services** (which provide data).

While WPILib encourages putting everything into a `Subsystem`, we found that for high-performance robots, this creates two major problems: **1-Tick Latency** and **CPU Bottlenecks**. The Service system was designed to solve both.


> [!NOTE]
> This concept was inspired by 4451's VirtualSubsystem which solves the same problem in a slightly different way. [View 4451's VirtualSubsystem](https://github.com/frc4451/Riptide2025/blob/main/src/main/java/frc/robot/util/VirtualSubsystem.java)

## The Problem: The Sequential Bottleneck
Standard WPILib `Subsystem` classes run their `periodic()` methods sequentially. If you have 10 subsystems, they run one after another on a single CPU core.

1. **1-Tick Latency:** If the `Vision` subsystem is registered alphabetically after the `Drive` subsystem, the Drive command will use Vision data from the *previous* loop (20ms ago) because the current loop's vision data hasn't been processed yet.
2. **Thread Blocking:** "Heavy" tasks, like parsing a large UDP vision packet or calculating complex aiming lead-compensation, block the main thread. This prevents other code from running and can lead to loop overruns (the "Robot Loop Overrun" warning).

## The Solution: The Sequential Service Block
To solve this, we moved all "Data Providers" (Vision, PDH, Driver Controls) into a **Sequential Service Block**. These run at the very beginning of the `robotPeriodic()` loop, before the `CommandScheduler` or the `Superstructure` logic. Although originally designed to run in parallel, we switched to sequential execution because concurrent updates corrupted AdvantageKit's internal hash maps (causing infinite loops and 100% CPU spikes), created HAL lock contention when reading joystick states, and spawned unnecessary thread overhead that outweighed the benefits on the roboRIO.

### The Execution Flow
Every 20ms, the robot follows this strict hierarchy:
1. **Sequential Services (`ServiceManager.updateAll()`)**: Vision, PDH, and Controls all run sequentially on the main thread.
2. **Synchronous Coordinator (`Superstructure`)**: Once all services finish, the Superstructure looks at the fresh data and decides on the robot's goal state.
3. **Command Execution (`CommandScheduler.run()`)**: The scheduler runs logic and sets motor outputs based on the freshest decisions.

## Implementation Details

### `BaseService.java`
A Service is any class that extends `BaseService`. Unlike a Subsystem, it does not "require" hardware. It automatically registers itself with the `ServiceManager` using Java Reflection to determine its name:

```java
public abstract class BaseService implements Monitored {
  public BaseService() {
    this.name = this.getClass().getSimpleName();
    ServiceManager.register(this);
  }
  public abstract void update();
}
```

### `ServiceManager.java`
The manager uses a sequential loop to execute the `update()` methods. This guarantees that all required targets and joystick inputs are **0 ticks old** when logic is evaluated by the `Superstructure`. Previously, this used a `parallelStream()` to execute methods simultaneously. However, this caused severe architectural issues with AdvantageKit Thread-Safety and WPILib HAL Lock Contention on the RoboRIO. We found that the overhead of dynamic threading far outweighed the cost of reading input data synchronously!

### Automatic Performance Profiling
Because the `ServiceManager` handles all service execution, it automatically logs how long each service takes to run in milliseconds:
`Logger.recordOutput("ServicePerformance/" + service.getName() + "Ms", ...);`
This allows us to identify exactly which data provider is slowing down our loop using AdvantageScope.

## Where does my code go?

| Feature | **Subsystem** | **Service** |
| :--- | :--- | :--- |
| **Base Class** | `SubsystemBase` | `BaseService` |
| **Primary Purpose** | Actuation (Motors, Servos) | Data (Vision, Sensors, Joysticks) |
| **Execution** | Sequential (Main Thread) | Parallel (Multi-threaded) |
| **Exclusivity** | Controlled by `Requirements` | Shared (Any class can read data) |
| **Logic** | State Machines / Movement | Data Parsing / Filtering |

### Example
Even though the PDH provides data (current/voltage), it is a **Subsystem**. This is because the PDH has the physical ability to actuate (switchable ports). By making it a Subsystem, we ensure that the WPILib command system can manage exclusive access if we ever need to toggle those ports.

## Health Monitoring
Both Subsystems and Services implement the `Monitored` interface. This allows the `Superstructure` to maintain a single array of every component on the robot to check for `isHealthy()` and `clearFaults()`, regardless of whether that component is a physical motor or a software data stream.
