# Basic Subsystems

Our robot is composed of several "basic" subsystems. These classes manage specific hardware but do not make complex game-state decisions (that is the job of the `Superstructure`). 

All subsystems follow the **IO Interface Pattern** (e.g., `Arm`, `ArmIO`, `ArmIOSpark`, `ArmIOSim`).

## Intake Arm (`Arm.java`)
* **Hardware:** A single NEO motor geared 112:1.
* **Control:** Uses SparkMax MAXMotion position control.
* **Smart Syncing:** Because absolute encoders (CANcoders/ThroughBores) can have update delays, we use the motor's internal relative encoder for the high-speed PID loop. In `ArmIOSpark`, we continuously check if the arm is stationary; if it is, we sync the internal encoder to the absolute encoder's position to silently eliminate drift.

## Spinner & Indexer (`Spinner.java`, `Indexer.java`)
* **Hardware:** Simple NEO / NEO 550 roller systems.
* **Control:** Open-loop voltage control (e.g., `INTAKE_VOLTAGE = Volts.of(12.0)`). 

## Climb (`Climb.java`)
* **Hardware:** A winch system driven by a SnowBlower motor. 
* **Safety limits:** We monitor physical limit switches (`inputs.upperLimit` and `inputs.lowerLimit`). If a limit is hit, the IO layer completely cuts voltage in that direction to prevent destroying the mechanism.
* **Simulation:** `ClimbSim.java` is highly advanced. It dynamically switches between two different `LinearSystem` physics plants depending on whether the hook has grabbed the bar (`m_plantExtending` vs `m_plantClimbing`), accurately simulating the shift in mass from moving just the arm to lifting the entire 130lb robot.

## Power Distribution Hub (`PDH.java`)
A passive subsystem that monitors the REV PDH. It logs total current, channel usage, and triggers AdvantageKit Alerts for brownouts or sticky hardware faults.