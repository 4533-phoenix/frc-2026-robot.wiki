# Drivetrain & High-Frequency Odometry

Our swerve drive does a lot more than just move the robot. It is responsible for hyper-accurate field localization.

## 200Hz Spark Odometry Thread
Standard WPILib loops run at 50Hz (every 20ms). This isn't fast enough to capture rapid wheel movements. We use a custom version of `SparkOdometryThread` (originaly by Mechanical Advantage) running at **200Hz**:
* It uses a WPILib `Notifier` to run a background thread.
* We use a custom `PrimitiveQueue` (a GC-free, lock-free array) to store timestamps, drive positions, and turn positions.
* The main `periodic()` loop drains these queues and feeds them into the `SwerveDrivePoseEstimator` sequentially to recreate the exact path the robot took between 20ms loops.
* We also use SparkTap heavily for high accuracy low latency data here as we call `getLatencyCompensatedPosition()` which calculates the instantaneous position of all drive motors instead of their last reported position.

## Dual Gyro Drift Compensation
We use two gyroscopes on the main bot, a **NavX** and a **Redux Canandgyro**. We do this to get a low latency and low drift "Virtual Gyro" out of two cheaper gyros.
* **NavX:** Used as the primary heading source due to its low USB latency.
* **Canandgyro:** Used as a reference source.
Because the NavX can drift over a match, `GyroIODual.java` compares the two sensors when the robot is physically stationary (velocity < 1 deg/s). If they disagree by more than `0.5` degrees, it slowly applies a `driftOffset` to the NavX reading to pull it back to reality.