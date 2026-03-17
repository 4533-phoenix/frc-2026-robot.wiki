# The Phoenix Architecture

Our 2026 robot, Phoenix, uses a highly modular, interface-driven architecture built around **AdvantageKit**. 

## The IO Interface Pattern
Every hardware subsystem is split into three parts:
1. **The Subsystem Class** (e.g., `Arm.java`): Contains the high-level logic, state machines, and AdvantageKit logging. It *never* talks to hardware directly.
2. **The IO Interface** (e.g., `ArmIO.java`): Defines the `Inputs` object (telemetry) and the methods to control the hardware.
3. **The IO Implementations**:
   * `ArmIOSpark`: The real hardware implementation using REV motor controllers.
   * `ArmIOSim`: A physics-based simulation of the arm.

This allows us to write our robot logic once and run it on the real robot, in a simulator, or via replay.

## The Superstructure Pattern
Instead of subsystems talking directly to each other or binding complex command groups to joystick buttons, we use a central `Superstructure.java` orchestrator. 
* It reads the global state (e.g., "Is the driver holding the shoot button?", "Where are we on the field?").
* It manages physical interlocks (e.g., automatically stowing the arm if `climbMode` is engaged).
* It passes targets from the vision/odometry system down to the shooter and drivetrain.