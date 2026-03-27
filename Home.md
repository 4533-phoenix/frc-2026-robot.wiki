# Welcome to the Phoenix 2026 Robot Wiki!

Welcome to the official documentation for **FRC Team 4533 (Phoenix)'s 2026 Robot Code**.

This wiki serves as the central knowledge base for understanding how our robot works under the hood. Our codebase is built on top of the **AdvantageKit** framework to support full log-replay and physics simulation, but we've taken it several steps further with custom native C/C++ libraries, sub-millisecond CAN interception, and a zero-allocation UDP vision pipeline. All of the code in this repository was written over the 2026 build season.
## Team Contributors

Our codebase represents a massive engineering effort during the 2026 season, totaling over **37,800 lines of code** added.

* **Drake (`drakeerv`)** — *Senior Lead Programmer*
    * **Contribution:** 99.61% (37,715 ++ / 24,388 --)
    * **Focus:** **Sole Architect and Developer.** Responsible for the entire Phoenix framework, SparkTap CAN interception, Whacknet UDP pipeline, and 200Hz odometry. Authored all documentation and managed 100% of code reviews and deployments.
* **Dawson (`dawson126` & `Toaster68`)** — *Sophomore Programmer*
    * **Contribution:** 0.37% (139 ++ / 76 --)
    * **Focus:** Implementation of initial intake draft and minor logic fixes.
* **Melissa (`Mel0226`)** — *Mentor*
    * **Contribution:** 0.02% (8 ++ / 8 --)
    * **Focus:** Tuning of specific constant values within the codebase.

## Where to Start
If you are new to the codebase, we recommend reading through the wiki in this order:
1. **[[Philosophies]]**: Understand the core design principles (like the `Units` API and zero-allocation) that govern our code.
2. **[[The Phoenix Architecture]]**: Learn about our IO interface pattern and how we separate hardware from logic.
3. **[[Basic Subsystems]]**: Get familiar with the simpler mechanisms like the Arm, Indexer, and Climb.
4. **[[Superstructure Coordination]]**: See how we tie all the basic subsystems together into a cohesive, automated machine.

## Advanced Topics
For advanced programmers looking to understand our custom integrations:
* **[[Whacknet ‐ UDP Vision Protocol]]**: How we get zero-latency vision data from our Rust coprocessor (Chalkydri).
* **[[SparkTap ‐ CAN Interception]]**: How we bypass Java CAN delays using shared native memory.
* **[[Drivetrain & Odometry]]**: How our 200Hz odometry thread works.

