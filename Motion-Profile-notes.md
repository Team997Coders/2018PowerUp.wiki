[Pathfinder link](https://github.com/JacisNonsense/Pathfinder/wiki/Pathfinder-for-FRC---Java)

[South Eugene Robotics 2521](https://github.com/SouthEugeneRoboticsTeam/PowerUp-2018/blob/development/src/main/java/org/sert2521/powerup/autonomous/Autonomous.kt)

[Tigertronics follower code](https://github.com/team2053tigertronics/Robot2018/blob/master/Robot2018/src/Pathfinder/TestFollower.cpp)

Just some quick notes on my research into motion profiling.  More work is necessary.  There are three main pieces to motion profiling:
* Waypoint definition
* Path Generation
* Path following

I have made progress on the first two items using code that I have found through research on Chief Delphi, github and detailed google searches.  I have a java application that can help to define/plan the waypoints and generate either a list of those waypoints, or a full list of the entire path as a CSV file to load into the robot and follow.  I also have a second process that allows me to create a java method with these waypoints and then generate the path list (a trajectory) on the robot.

I now am at the point where I need to create a path follower on the robot and then tune the robot's response.
