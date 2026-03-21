# AdvantageKit & Logging

Our robot is built around **AdvantageKit**, a framework developed by Team 6328 that enables "Log-Driven Development." This means we log every single input from the hardware so that if something goes wrong in a match, we can replay the log in a simulator and the code will execute *exactly* as it did on the field.

## The IO Pattern (`@AutoLog`)
To make replay possible, the main subsystem logic can never directly read a sensor. Instead, it reads from an `Inputs` object.
* In our IO interfaces (e.g., `ArmIO.java`), we define an `Inputs` class annotated with `@AutoLog`.
* AdvantageKit automatically generates a class called `ArmIOInputsAutoLogged`.
* In `periodic()`, we call `io.updateInputs(inputs);` and then `Logger.processInputs("Arm", inputs);`.
* **In Real/Sim mode:** The logger saves these inputs to the USB drive.
* **In Replay mode:** The logger ignores the hardware and injects the recorded inputs back into the subsystem.

## Unofficial REV Compatible Logger (URCL)
Because we use REV motor controllers heavily, we integrate **URCL** in `Robot.java`:
```java
Logger.registerURCL(URCL.startExternal());
StatusLogger.disableAutoLogging(); // Disable REVLib's built-in logging
SignalLogger.stop(); // Disable CTRE's built-in logging
```
This automatically captures all CAN bus traffic from our SparkMax and SparkFlex controllers and logs it directly to AdvantageKit without us having to write extra telemetry code. We disable the vendors' built-in USB loggers to save CPU/disk bandwidth and ensure all data is chronologically synced in one `.wpilog` file.

## `@AutoLogOutput` and Manual Logging
We don't just log hardware inputs; we also log what the code *thinks* it should be doing.
* **State/Goals:** We use the `@AutoLogOutput` annotation on fields like our state machine `Goal` enums.
* **Math/Odometry:** We use `Logger.recordOutput()` for dynamic calculations, like the output of our `Aiming` math (`Aiming/TargetRotation`) and our PathPlanner trajectories (`Odometry/Trajectory`). This lets us open AdvantageScope and visually see exactly where the robot was aiming or planning to drive!

## Replay Mode
To run Replay Mode, change `Constants.SIM_MODE` to `Mode.REPLAY`.
In `Robot.java`, Replay Mode calls `setUseTiming(false)`. This tells the robot loop to run as fast as your computer's CPU can handle, meaning you can replay an entire 2.5-minute match in just a few seconds to verify if a code fix solved a bug!
