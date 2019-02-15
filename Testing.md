## Where we test
### Continuous Integration
Whenever changes are committed and pushed to a branch, the Azure Pipeline builds the code and runs automated unit tests. These tests ensure that there are no errors or regressions in the code.

For continuous integration to be useful, it is important to write unit tests for any new code. Theses tests ensure the functionality of specific pieces of code.

### Plyboy
During build season, the robot is not available to test. For changes that require driving or motors, Plyboy is a good alternative. It can be used to test prototypes of mechanisms as well.

### RoboRIO
If the changes don't involve sensors or motors, they can be tested on a roboRIO that is plugged into a wall. The code can be deployed over a USB connection.

### Locally
Using the `gradlew simulateJava` task to run the code locally. This can be useful to test small pieces of logic that don't require the robot or roboRIO software to test on.

### Practice / Competition Robot
The practice and competitions robots are the best way to test code because it is the same environment that the robot code will actually run in a match. Although the two robots are supposed to be functionally identical, there may be small differences, and in some cases, it might be important to test on the competition robot.

## When we Test
Before any code is merged into the main branch, it is required that all code be tested (preferably on a robot) and continuous integration builds and checks successfully. This ensures that when everyone else starts us to use the updated code, the code will work correctly.

It's also important at competition to make sure that new code has been tested before it gets used in a match so that the robot doesn't end up dead on the field.

## Pull Requests
When code is ready to go into the main (master) branch, it should be tested and all unit tests should pass. A pull request can be created to merge the branch that the addition has been made on with the master branch. Before the code can be merged, someone must review the pull request. After the pull request is approved, the author can merge it when they feel that it is ready.