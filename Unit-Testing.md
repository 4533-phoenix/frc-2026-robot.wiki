# Unit Testing

Because our architecture separates hardware (IO layers) from logic (Subsystem classes), we can run extensive unit tests on our robot logic without needing a real roboRIO or physical motors.

Our tests are located in `src/test/java/frc/robot/`.

## WPILib HAL Initialization
To run tests locally on a laptop, WPILib's Hardware Abstraction Layer (HAL) must be initialized, or classes like `Timer`, `Alert`, and `DriverStation` will instantly crash the JVM.
Every test class includes this setup block:
```java
@BeforeAll
public static void setup() {
  assert HAL.initialize(500, 0);
}
```

## Mocking Hardware
To test subsystem logic, we create "Dummy" IO implementations. For example, in `ShooterTest.java`, we create `DummyFlywheelIO`. 
Instead of sending CAN frames, the dummy IO simply records what the subsystem *tried* to do (`lastCommandedVelocity`). We can then `assertEquals` to ensure the logic commanded the correct speed based on the simulated conditions.

## Math & Logic Testing
We extensively test utility classes. For example:
* `FieldUtilTest` ensures our Blue/Red alliance flipping math correctly mirrors X/Y coordinates across the 16.54m field.
* `ShooterKinematicsTest` tests our `InterpolatingDoubleTreeMap` to ensure that if the robot is too close or too far, the interpolation clamps safely instead of commanding impossible servo lengths.