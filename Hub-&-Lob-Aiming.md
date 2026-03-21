# Hub & Lob Aiming

Aiming is handled in [`Aiming.java`](https://github.com/4533-phoenix/frc-2026-robot/blob/main/src/main/java/frc/robot/util/Aiming.java), which generates a `AimingResult` (Target Rotation, Distance, HasTarget).

## Two-Pass Lead Compensation
To shoot while moving, we have to aim at where the hub *will be* relative to the robot when the game piece arrives.
1. **Pass 1:** We calculate where the shooter mechanism is physically located on the robot using the *current* robot rotation. We then offset the target by `Field Velocity * Time of Flight` to get a "Virtual Target", giving us a rough target angle.
2. **Pass 2:** As the robot rotates to that rough angle, the physical location of the shooter shifts. We re-calculate the shooter's physical position using the *estimated* angle from Pass 1, and compute the final precise aiming angle.

## Lob Target Selection
When in the lobbing zone, the robot dynamically picks the best lobbing target. We define a left and right target line segment (`LOBBING_TARGET_HALF_LENGTH = 0.5m`). The algorithm checks which line segment is closer, clamps the Y-coordinate to the bounds of the line, and aims the robot at that point.
