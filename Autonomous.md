## Command based Framework
The robot code operates using a command framework. Mechanisms on the robot are modeled as subsystems in the code. They can do basic things like send data to a motor or log data.

To make subsystems do things, commands are used. Commands can `require` certain subsystems meaning that they must be the only command running for that subsystem. Commands can be run on the robot as a default command when there are no others, as a command bound in `OI` to joystick buttons, or as an autonomous command.

The analog selector on the robot chooses which autonomous command to run. Commands can be put together in command groups that run commands in sequence and in parallel. This is how autonomous commands are made from basic building blocks.

## PID
One way to control the position or velocity of motors on the robot is a PID loop. PID stands for proportional, integral, derivative. All it does is take an input (like the distance that the robot has driven) and determines the error between that input, and where the setpoint that it is trying to get to. A mathematical formula is applied to the error using P, I, and D parameters as factors in the equation, producing an output. The output can be used to make a change (like drive a motor to move the robot closer to the setpoint).

The P or proportional makes the output partly proportional to the error in the system. The I or integral continually adds the error over time and makes the output partly proportional to that value. This is useful in times when there isn't enough output to change the error, so the integral builds up and applies a larger output. The D or derivative makes the output partly proportional to the instantaneous rate of change of the error (how quickly the error is changing). This is useful to control things like acceleration and slow down more quickly when approaching the setpoint.