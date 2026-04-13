# Shooter Kinematics

Our shooter requires setting both Flywheel RPS and Hood Angle based on the distance to the target.

## Linear Regression Kinematics
In [`ShooterKinematics.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/subsystems/shooter/ShooterKinematics.java), instead of relying on discrete interpolated maps (which can cause jagged, piecewise transitions between setpoints), we utilize continuous linear regression models. 

By gathering empirical shot data at known distances on the field, we calculated a line of best fit (`y = mx + b`) for our shooter's physics. Using the formula `(SLOPE * distance) + INTERCEPT`, the code instantaneously calculates the exact required Flywheel RPS and estimated Time of Flight (TOF) for any valid distance. 

Currently, our mechanical launch angle remains fixed at a steep 85 degrees (`DEFAULT_HOOD_ANGLE`) for hub shots, allowing the continuously scaling flywheel speed alone to dictate the shot's range.

## Translating Angles to Actuator Length
We use a linear PWM servo to adjust the hood angle. Because the hood is a triangle pivot linkage, the relationship between Servo Length and Hood Angle is non-linear.

In [`Shooter.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/subsystems/shooter/Shooter.java), we use the **Law of Cosines** (`c^2 = a^2 + b^2 - 2ab*cos(C)`):
```java
double a = GROUND_LINK_DISTANCE;
double b = CRANK_ARM_LENGTH;
double servoLengthSquared = (a*a) + (b*b) - (2*a*b * Math.cos(internalTheta));
```

This guarantees exact physical angles regardless of the mechanical linkage non-linearities.
