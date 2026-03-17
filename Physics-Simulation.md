# Physics Simulation

We heavily utilize Software-in-the-Loop (SITL) simulation. By changing `Constants.SIM_MODE` to `Mode.SIM`, the `RobotContainer` instantiates `*IOSim.java` implementations for every subsystem instead of the real hardware.

This allows our programming team to test complex logic, automated sequences, and PathPlanner autos without needing the physical robot.

## How Subsystem Simulators Work
Inside a standard `*IOSim` class (like `ArmIOSim` or `SpinnerIOSim`), we wire together three things:
1. **The Simulated Motor Controller:** `SparkMaxSim` or `SparkFlexSim`. This pretends to be the REV motor controller and handles the closed-loop PID math.
2. **The Physics Model:** WPILib classes like `SingleJointedArmSim` or `DCMotorSim`. We feed these models the gear ratio (`REDUCTION`), the motor type (`GEARBOX`), and the mechanism's mass/moment of inertia.
3. **The Loop:** In `updateInputs()`:
   * We get the simulated voltage from the Spark: `sparkSim.getAppliedOutput() * RoboRioSim.getVInVoltage()`.
   * We apply that voltage to the physics model and step time forward by 20ms: `physicsSim.update(0.02)`.
   * We feed the resulting physical velocity back into the Spark's simulated encoder: `sparkSim.iterate(...)`.

## Advanced Simulation: The Climber
Our `ClimbSim.java` is a custom physics model that goes beyond standard WPILib classes. 
* It maintains two separate `LinearSystem` physics plants: `m_plantExtending` (which only moves the mass of the arm) and `m_plantClimbing` (which must lift the 130lb mass of the entire robot).
* When the simulated climber reaches `m_maxHeight`, it sets `m_isHooked = true`. 
* On the next loop, it seamlessly swaps the physics plant to simulate the heavy load of pulling the robot off the ground!
* It even simulates the custom spring force pushing the arm up, and models the worm gear friction so the arm doesn't fall back down due to gravity when the motors turn off.

## Advanced Simulation: Vision (`VisionIOSim`)
To test our aiming logic and pose estimation, `VisionIOSim.java` accurately fakes an AprilTag camera.
* It takes the robot's simulated pose and the camera's physical 3D offset (`Transform3d`).
* It loops through the `AprilTagFieldLayout`. 
* If a tag is within the camera's `maxRangeMeters` 