# Philosophies

When writing code for Phoenix, we adhere to a strict set of principles to ensure reliability, readability, performance, and **safety**.

## 1. Driver Intent is King
We trust our drivers. The robot should try its absolute best to do exactly what the driver asks, the moment they ask it, without arbitrarily locking them out. If you want information, we go more into detail on the [[Language of Intent]] wiki page.
* Drivers should be able to press any combination of buttons at any time, and the robot must accommodate them (e.g., driving, aiming, and spinning up the shooter simultaneously).
* We only ignore driver input if it will physically destroy the robot (e.g., the `Superstructure` refusing to deploy the intake arm while `climbMode` is active). Otherwise, the code executes the driver's will.

## 2. Safe Initialization (No Spontaneous Movement)
When the robot is enabled in the pits, on a cart, or in the shop, **it should not do anything**.
* Mechanisms (like the Intake Arm) boot up in an `UNKNOWN` state. They will not attempt to auto-home or move to a setpoint until an operator explicitly presses a button.
* If a mechanism moves and hits someone, it is because a human pushed a button, not because the code decided to move on its own. *(This successfully removes all liability from the programming team! :D)*

## 3. The "Dead-Man's Switch" (Stop on Release)
When the drivers let go of the controls, **nothing should keep moving**.
* We rely heavily on `whileTrue()` and `runHeld()` command bindings in `RobotContainer.java`.
* Outside of specific automated sequences, we do not use "toggle to run forever" logic.
* Our `Util.isMatchMode()` checks ensure that systems like the shooter only auto-spin when we are actually in a match. If the driver drops the controller, the default commands take over, joystick inputs drop to zero, and the robot comes to a complete, safe halt.

## 4. The `Units` API (No Random Doubles!)
A common source of bugs is passing a variable as degrees when a function expects radians, or inches instead of meters. We heavily utilize the WPILib `Units` API. The only exception of this is in hot loops where the overhead can not be tolerated.
* **Bad:** `public void setDistance(double dist)` (Is it meters? Inches?)
* **Good:** `public void setDistance(Distance dist)`
By using objects like `Meters.of(1.5)` or `RadiansPerSecond.of(50)`, the compiler enforces unit safety.

## 5. Zero-Allocation (GC-Free) Loops
The Java Garbage Collector stops the robot's execution to clean up unused memory. If this happens during a critical auto routine or vision update, the robot stutters.
* We avoid the `new` keyword inside `periodic()` loops.
* We use object pooling, pre-allocated arrays, and C++ structures like `PrimitiveQueue` and `PacketView` to avoid generating "garbage" memory during the match.

## 6. Pure Separation of Concerns
Hardware goes in the IO layer. Logic goes in the Subsystem. Coordination goes in the Superstructure.
If you find yourself importing `com.revrobotics.SparkMax` inside `Arm.java`, you are breaking the architecture. Hardware libraries are strictly confined to `*IOSpark.java` files.
