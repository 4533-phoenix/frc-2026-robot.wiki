# Shooter Kinematics

Our shooter requires setting both Flywheel RPS and Hood Angle based on the distance to the target.

## Interpolating Maps
In [`ShooterKinematics.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/subsystems/shooter/ShooterKinematics.java), we use WPILib's `InterpolatingDoubleTreeMap`. We measured optimal flywheel speeds and hood angles at known distances (e.g., 2.1m, 3.0m, 4.0m). The tree map automatically interpolates the values linearly for any distance in between.

## Translating Angles to Actuator Length
We use a linear PWM servo to adjust the hood angle. Because the hood is a triangle pivot linkage, the relationship between Servo Length and Hood Angle is non-linear. 

In [`Shooter.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/subsystems/shooter/Shooter.java), we use the **Law of Cosines** (`c^2 = a^2 + b^2 - 2ab*cos(C)`):
```java
double a = GROUND_LINK_DISTANCE;
double b = CRANK_ARM_LENGTH;
double servoLengthSquared = (a*a) + (b*b) - (2*a*b * Math.cos(internalTheta));
```

This guarantees exact physical angles regardless of the mechanical linkage non-linearities.