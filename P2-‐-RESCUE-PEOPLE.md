# GOAL
The goal of this practice is implementing the logic that allows our drone to detect faces of lost people and save their location so that they can be rescued afterwards.

# LOCATIONS
We are given the aproximate coords where the boat is located, where the drone starts, and the location of the survivors. We know that the position of the boat is exact, but the victims are not in that point, they are supposed to be near it.

The coords are given in Degrees, Minutes and Seconds, but using [transform coords page](http://rcn.montana.edu/Resources/Converter.aspx), we can easily get the position in UTM terms.

# ACTUATORS AND DRONE CONTROL
There are three forms of controlling the drone. The first is giving the position, so that the robot will try to reach it, and also yaw. The second is giving velocities, in x, y and z, and also the yaw. Finally a mixed control, giving speed in x and y, and the z height to mantain, and yaw.

In this exercise i will use the position control, to be precise in the location of the robot, and the velocity control, so that the drone moves faster between locations. I leave the yaw 0, so the robot will not face the location is moving to.
