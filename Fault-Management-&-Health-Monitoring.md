# Fault Management & Health Monitoring

In a high-stakes match, a disconnected CAN wire or a browned-out motor controller can cost you the game. Instead of burying print statements in `periodic()` loops, Phoenix uses a centralized, zero-allocation **Health Monitoring Architecture** located in `frc.lib.monitor`.

This system continuously evaluates the hardware state of the entire robot, reports human-readable errors to the driver dashboard via WPILib `Alert`s, and allows the drive team to clear sticky faults globally with a single button press.

## 1. The Monitor Registry
We treat hardware health as a universal requirement. Any subsystem or background service that interacts with hardware must implement the `Monitored` interface, which requires two methods:
* `boolean isHealthy()`
* `void clearFaults()`

To enforce this, our subsystems extend `MonitoredSubsystemBase` and our services extend `MonitoredBaseService`. When one of these classes is instantiated (e.g., the `Arm` or the `Vision` service), it automatically adds itself to the static `MonitorRegistry`. 

This means the `Superstructure` can instantly query the health of the *entire* robot or clear every fault on the CAN bus by simply calling `MonitorRegistry.isHealthy()` or `MonitorRegistry.clearFaults()`, without needing references to every individual subsystem.

## 2. Zero-Allocation "Checkers"
Converting CAN status frames into human-readable strings (like `"Brownout, Overcurrent"`) is dangerous to do in a 50Hz `periodic()` loop. Creating new `String` objects every 20ms will quickly fill the heap, triggering the Java Garbage Collector and causing the robot loop to stutter.

To solve this, we use **Gatekept Checkers** (`SparkMonitor`, `GyroMonitor`, `PDHMonitor`) paired with `FaultUtil`.

### How it works:
Instead of asking the motor controller for a String, our IO layers retrieve the faults as a raw 32-bit integer bitfield (e.g., `motorView.getActiveFaults()`). 
Inside `SparkMonitor.java`, we compare this integer against a cached `lastFaults` integer:
```java
if (status[0] != lastFaults) {
  lastFaults = status[0];
  fault.set(lastFaults != 0); // Trigger the WPILib Alert

  if (lastFaults != 0) {
    sb.setLength(0); // Clear the existing StringBuilder (Zero-allocation!)
    sb.append(name).append(" Faults: ");
    FaultUtil.appendSparkFaults(sb, lastFaults);
    fault.setText(sb.toString());
  }
}
```
By utilizing an integer-gatekeeper and reusing a `StringBuilder`, the monitor uses **0 bytes of memory** during standard operation. It only allocates a new String on the exact frame a piece of hardware breaks.

## 3. Dynamic Gyro Monitoring
Because our robot utilizes a dual-gyro setup (NavX + Canandgyro), `GyroMonitor` is designed to be completely hardware-agnostic. 
The IO layer passes an array of connected gyro types and their corresponding fault bitfields. If the hardware configuration changes (e.g., a gyro unplugs or a new one is added), `GyroMonitor` detects the array size difference and dynamically resizes its WPILib `Alert` pool via `syncPool()` to match the hardware.

## 4. Asynchronous Global Fault Clearing
During a match, if a motor controller throws a "Sticky Fault" (a fault that occurred in the past but is no longer active), the driver station will continue to flag it. 

To let the pit crew clear these easily, the `Superstructure` listens to a NetworkTables boolean topic (`"SmartDashboard/ClearFaults"`). When triggered, it tells the `MonitorRegistry` to clear faults across the entire robot.

Because clearing faults over the CAN bus is a heavy operation that can block the main thread, we wrap the call in an asynchronous future:
```java
if (currentClearFaults && !lastClearFaults) {
  CompletableFuture.runAsync(this::clearFaults)
      .thenRun(() -> clearFaultsPublisher.set(false))
      .exceptionally(ex -> {
          DriverStation.reportError("Clear Faults Crashed: " + ex.getMessage(), true);
          return null;
      });
}
```
This offloads the CAN bus traffic to a background thread, ensuring the drivetrain and odometry loops never skip a beat while the hardware resets.