# Superstructure Coordination

In many FRC codebases, subsystems talk directly to each other (e.g., the Intake tells the Indexer to spin, the Indexer tells the Shooter it has a piece). This creates spaghetti code and race conditions. 

Instead, we use a central **`Superstructure.java`** orchestrator.

## State Management
The Superstructure runs every 20ms and evaluates the entire state of the robot:
* **Where are we?** It reads the Drive pose and checks if we are inside `SHOOTER_ZONE` or `LOBBING_ZONE` (`Constants.java`).
* **What is the aim?** It calls `Aiming.computeHubAiming()` or `Aiming.computeLobAiming()` to get the required angle and distance.
* **Are we climbing?** It maintains a `climbMode` state.

## Physical Interlocks
To prevent the robot from destroying itself, the Superstructure acts as a gatekeeper. For example, the operator cannot deploy the intake arm if the robot is climbing:
```java
public Trigger canDeployArm() {
  return climbMode.negate().and(climb.isDown()).and(arm.isDeployed().negate());
}
```
If `climbMode` is toggled ON, the Superstructure immediately overrides the arm goal and forces it to retract.

## Consolidated Triggers
Instead of checking 5 different subsystems in a command sequence, the Superstructure provides consolidated `Trigger` objects.
For example, `isReadyToShoot()` checks:
1. Do we have a valid vision/odometry target?
2. Is the drivetrain rotated to within `3.0` degrees of the target?
3. Is the flywheel at the correct RPS?
4. Is the hood servo at the correct angle?

Commands bind to these triggers natively:
```java
driverController.rightTrigger()
    .and(superstructure.isReadyToShoot())
    .whileTrue(indexer.run());
```