## Purpose

The swerve algorithm's purpose is to satisfy the following:

- **Input:** Target robot movement speed, including 2D linear velocity, and angular velocity. Position and velocity are supplied in the form (forward, leftward), angular velocity is supplied with positive as counterclockwise.
- **Output:** Target orientation and drive speed for *each* swerve module on the chassis. These outputs are set in the swerve motors' PID controllers, and the actual seeking of these values is handled by them.

The outputs described should create the desired robot motion supplied in the input to the swerve algorithm.

## Body to Corners

In order to compute the desired PID targets for each swerve module, the desired robot motion must be converted to desired motion for each corner of the robot, at which the swerve modules are located. Each corner is modeled as a point, so their movements are each represented by a single 2D vector.

The desired velocities of each swerve module on the chassis can be separated into a linear component and an angular component.

### Linear Component

The linear component of the swerve velocities is the part which creates linear motion of the whole robot without rotation. As a result, the linear component will yield the same velocity for all swerve modules, making this the simpler component.

The desired velocity of each swerve contributed to by the linear component of the desired robot motion is simply equal to the desired linear velocity of the robot itself. In other words, if the robot is moving in a straight line without rotating, then all of its swerves are moving at that same velocity.

### Angular Component

The angular component creates rotational motion of the robot, overall not contributing to linear motion.

<img width="623" alt="Swerve rotation diagram" src="https://github.com/Team801Horsepower/robot-code-2024/assets/79615262/1d5bcc49-54bb-490a-aa58-534700b51e5a">

This page has not yet been completed.