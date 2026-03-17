# Contributing

We welcome contributions from all software team members! To ensure our code remains stable for competitions, follow this workflow:

## 1. Branching Strategy
* **Never commit directly to `main`.** 
* Create a branch for your feature (e.g., `feature/auto-aim`, `fix/intake-jam`).
* *Note:* If you are at a competition, you can create a branch starting with `event` (e.g., `event/tx-district`). Our `build.gradle` contains a custom task that automatically commits your working changes on `event` branches every time you deploy to the robot, ensuring we never lose uncommitted panic-fixes!

## 2. Spotless Formatting
We use **Spotless** to enforce a uniform code style. 
* Java is formatted using Google Java Format.
* C/C++ is formatted using `clang-format`.
Before submitting a Pull Request, run:
```bash
./gradlew spotlessApply
```
If you forget, the GitHub Actions CI workflow (`formatting.yml`) will fail your PR.

## 3. Merging
We only merge PR's that pass all CI pipelines.

# Extra Tips:
I set up the C IDE correctly for VSCode on Windows (and Linux!). Simple press F1 and type `C/C++: Select a Configuration...` and select either RoboRIO-Windows or RoboRIO-Linux based on your platform!