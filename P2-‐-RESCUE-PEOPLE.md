# GOAL
The goal of this practice is implementing the logic that allows our drone to detect faces of lost people and save their location so that they can be rescued afterwards.

# LOCATIONS
We are given the aproximate coords where the boat is located, where the drone starts, and the location of the survivors. We know that the position of the boat is exact, but the victims are not in that point, they are supposed to be near it.

The coords are given in Degrees, Minutes and Seconds, but using [transform coords page](http://rcn.montana.edu/Resources/Converter.aspx), we can easily get the position in UTM terms.

# ACTUATORS AND DRONE CONTROL
There are three forms of controlling the drone. The first is giving the position, so that the robot will try to reach it, and also yaw. The second is giving velocities, in x, y and z, and also the yaw. Finally a mixed control, giving speed in x and y, and the z height to mantain, and yaw.

In this exercise i will use the position control, to be precise in the location of the robot, and the velocity control, so that the drone moves faster between locations. I leave the yaw 0, so the robot will not face the location is moving to, this is called Heads Free Mode.

# FACE DETECTION
Haar Cascades from opencv is used for detecting faces of the victims near the search point.

# SOLUTION

# PROBLEMS
I faced some problems while trying to get to the solution. Most of them i was able to solve them, but there is one of them that remains unsolved. However, it is not that important. I am refering to the fact that when a face is detected, the circle drawed does not correspond to the face in the ventral image. This is because i rotate the image so that the face detection works, and when i tried to calculate the transform between those images i could not make the circle be on top of the face. 

Despite this, the position of the victim is correct, and the only problem is the visualization. I leaved the red circle as a trace, to show that the drone is detecting the face, although it does not corresponds to the face. 

Apart from that, there are some moments when we can see two circles in the ventral image, this is because faces are detected when they are in a vertical position in the image, but it could be inverted too. So the faces can be detected twice. However, as i have a function that checks that the victim is not too close to another it only adds the position of that survivor once.

This is again a problem of visualization, it does not affect to getting the correct location of the victims.

# VIDEO
Finally, I attach a video of the algorithm working. When travelling between boat and the survivors zone it is speeded 3x, and when doing the spiral and detecting faces is speeded 2,5x. It is done so that the video does not last more than 3 minutes. [YouTube video](https://www.youtube.com/watch?v=4KRqRkMZWds)


