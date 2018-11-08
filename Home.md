Welcome to the 2019-2706-Robot-Code wiki!


# How we set up Gradle

1. Downloaded [gradle binaries](https://gradle.org/releases/).
2. Made gradle wrapper in the folder.

```
./gradle wrapper --gradle-version <Latest Version>
```
3. Did build init with java application.
```
./gradlew init --type java-application
```
4. Remove test package from src folder, and rename the main package name to a team specific one
5. Make a Robot.java class that extends a type of `RobotBase` and put it in the main package
6. Copied the getting started from GradleRIO Github page into build.gradle. Changed robot main class the Robot.java class including its package. Added additional necessary libraries.
7. Opened the project in IntelliJ. 