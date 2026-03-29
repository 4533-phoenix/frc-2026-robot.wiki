# The Language of Intent

The first rule of Phoenix has always been: **Driver Intent is King.** We designed our subsystems and superstructure to accommodate whatever the driver asks for. However, during the iteration of our 2026 codebase, we hit a "hard wall" in our pipeline.

We realized that even though our **Superstructure** was ready to execute high-level intent, the driver was still forced to speak "Robot Language" to get those ideas across. The controls themselves became a translation bottleneck.

## Evolution of the Idea
We originally thought that by providing a cubic curve on the joysticks and high-level triggers in the code, we were capturing intent. We weren't. We were just capturing **actions**. 

The driver has to spend hundreds of hours learning the specific quirks of the drivetrain's acceleration and the shooter's physics just to translate their own brain's "idea" into a joystick position. For the programmer, this language is natural because they wrote the dictionary. For the driver, it is a second language they are forced to learn.

To break down this wall, we introduced a **Translation Layer** between the driver’s brain and the robot’s physics.

## The Bilingual Interpreter Analogy
Think of the robot and the driver as two people who speak different languages. 
* **The Robot** speaks "Physics": Velocity vectors, Radians per second, and Voltage.
* **The Driver** speaks "Intent": *"I need to dodge that defender,"* or *"I am lining up a precise shot."*

Before this epiphany, the driver had to become fluent in "Physics." If the robot felt too "twitchy," we would slow down the robot's code. This is like forcing a fast speaker to stutter just so a slow listener can understand them, it limits the physical potential of the machine to match the limitations of the interface.

Our new architecture introduces a **Bilingual Interpreter (Control IO)**. The driver speaks "Human Intent" into the controller, and the code translates that into the optimal "Physics" the robot needs to execute that idea.

## The Architecture of Translation
Following our established **IO Pattern**, we treat the Human Operator as just another hardware sensor that needs an interface. Instead of reading raw `getLeftY()` values in our commands, we process them through a driver-specific profile.

1. **Subsystem Layer (The Metal):** The Drivetrain is unleashed. It has no arbitrary speed limits or heavy filtering in the low-level code. It is tuned to be as fast and responsive as the motors physically allow.
2. **Translation Layer (The Interpreter):** A `DriverIO` implementation. This layer contains the acceleration curves, deadbands, and "feel" settings. 
3. **Driver Profiles:** We can swap implementations (e.g., `DrakeProfile`, `NoviceProfile`). Each implementation translates raw input differently based on that specific human's "dialect" of driving.

## Contextual Translation
The "Interpreter" does not work in a vacuum. It listens to the **Superstructure** to understand the context of the conversation. 

A raw joystick value of `0.5` doesn't always mean the same thing. The Translator adapts:
* **Precision Mode:** If the Superstructure reports we are tracking a target (`hasTarget()`), the Translator can automatically "zoom in" the sensitivity of the rotation stick. The driver doesn't have to change how they move their thumb; the Translator simply realizes the driver is trying to be precise and scales the output language accordingly.
* **Dynamic Curves:** If the robot is driving at high speeds, the Translator might switch to a more aggressive S-curve to prevent tipping, but it only filters the *driver's request*, not the *robot's capability*.

## Why Decoupling Physics from Psychology Matters
By moving "feel" (psychology) out of the Subsystems and into the Translation Layer, we solve the engineering conflict of **PathPlanner vs. The Human.**

* **The Problem:** If you add a `SlewRateLimiter` to the `Drive` subsystem to keep a human from flipping the robot, your Autonomous routines are now also artificially slowed down. You are limiting your robot's potential 100% of the time to solve a 50% problem.
* **The Solution:** We leave the `Drive` subsystem "raw." PathPlanner can accelerate at the absolute physical limit of the NEO motors. The **Translation Layer** only applies limits to the human's "Intent" to ensure their thumbs don't command something the robot (or the human) can't handle.

## Conclusion
We no longer want our drivers to speak "Robot." We want them to think "Drive," and have the robot understand them perfectly. By treating the controls as a translator rather than a direct wire, we allow the robot to be as fast as physics allows and as smooth as the driver intends. 

**The goal is not to control the machine, it is to inhabit it.**