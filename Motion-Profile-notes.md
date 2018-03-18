### by Floyd Moore

I have been thinking about Motion Profiling for a while now and this year it is critical for a good performing autonomous robot.  If we can get this working well we WILL win matches.  I took some quick notes on my research into motion profiling.  More work is necessary.  There are three main pieces to motion profiling:
* Waypoint definition
* Path Generation
* Path following

## Here are some links to some of my research:

* [Pathfinder link](https://github.com/JacisNonsense/Pathfinder/wiki/Pathfinder-for-FRC---Java).  This is Jaci's main repository for the pathfinder library.  It has a number of good resources on how to implement motion profiling on your robot.  This along with a search in Chief Delphi under "motion profiling" and "pathfinder" were my main sources of information when I started this investigation.

* [South Eugene Robotics 2521](https://github.com/SouthEugeneRoboticsTeam/PowerUp-2018/blob/development/src/main/java/org/sert2521/powerup/autonomous/Autonomous.kt) (this code is in Katlan?? I don't know much about it except it is similar to java)

* [Tigertronics follower code](https://github.com/team2053tigertronics/Robot2018/blob/master/Robot2018/src/Pathfinder/TestFollower.cpp) (this code is in C++ so some translation is necessary) 

* [Simbotics (1114) MP Follower](https://bitbucket.org/kaleb_dodd/simbot2017public/src/6489a074974b264a42cd1c6b8290d604532aaea7/src/org/simbotics/frc2017/auton/drive/Drive2dProfile.java?at=master&fileviewer=file-view-default)

* [Trajectory Follower - Team 868 from 254s code](https://github.com/frc868/2017-robot/blob/master/src/lib/trajectory/TrajectoryFollower.java)

* [Waypoint and Trajectory Path Editor]
Clone [this](git@github.com:unbun/Motion_Profile_Generator2018.git) repository and pull it into eclipse.  You can then launch the Gui2 application to allow you to edit and manipulate waypoints to build a path.

## Notes:
I have made progress on the first two items using code that I have found through research on Chief Delphi, github and detailed google searches.  I have a java application that can help to define/plan the waypoints and generate either a list of those waypoints, or a full list of the entire path as a CSV file to load into the robot and follow.  I also have a second process that allows me to create a java method with these waypoints and then generate the path list (a trajectory) on the robot.

I now am at the point where I need to create a path follower on the robot and then tune the robot's response.

3/11/18 - After Wilsonville
path to a github repo with a follower implementation:[https://github.com/frc2609/PRESEASON2018MotionProfile/blob/master/src/org/usfirst/frc/team2609/robot/subsystems/Drivetrain.java](https://github.com/frc2609/PRESEASON2018MotionProfile/blob/master/src/org/usfirst/frc/team2609/robot/subsystems/Drivetrain.java)

* Chief Delphi post: [https://www.chiefdelphi.com/forums/showthread.php?t=161828&highlight=Pathfinder+follower](https://www.chiefdelphi.com/forums/showthread.php?t=161828&highlight=Pathfinder+follower)

* Link to 2017 code from [Team 2791](https://github.com/unbun/Robot_2017-With-Trajectory/blob/master/src/org/usfirst/frc/team2791/robot/commands/FollowPath.java) that implements the 254 follower.  While not the same as the pathfinder code, it is an example of the structure of the follower command.

* [https://github.com/codeNinjaDev/FRC-2018/blob/master/src/org/usfirst/frc/team3997/robot/auto/AutoRoutineRunner.java](https://github.com/codeNinjaDev/FRC-2018/blob/master/src/org/usfirst/frc/team3997/robot/auto/AutoRoutineRunner.java)

