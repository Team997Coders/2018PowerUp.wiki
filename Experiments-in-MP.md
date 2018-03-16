# Experiments to evaluate robot performance and feed forward into the MP implementation.
You will note that there this is a slightly different format than my other notes.  I decided to create a series of (relatively) simple experiments, some with necessary code to be developed, to identify critical parameters of the robot and tune other parameters and allow us to perform better in the long run.  

Note that these are "Experiments" they are not simple tasks.  Like in your Physics or Chemistry classes these experiments have actions and places to record your results.  Expect me and/or Chuck to review your results and essentially 'grade' you :-).  In jest this format should help you organize your work and get things done quicker.

These experiments are in order.  Since we are gathering data for the real robot, please use practice bot to do these experiments.  Please also complete them in order.

***

# 1. Experiment #1 - Calculating the Effective Wheel Diameter
Wheel diameter is a critical dimension to all the physical calculations.  It is critical that we get this number correct, however because of the action of friction,  carpet crush by tread, and wheel squash and other factors the effective wheel diameter, that which is accurate for our calculations, is different then the real measured diameter (4in in our case).

This experiment involves our old friend practice bot and the taped distance track on the floor.  This can be completed in T-16 as available.  

## Step 1:  
Tape out a straight course 10 ft long.  Mark the distances as accurately as possible every foot starting at the front of the robot's bumpers.  Use a piece of wood (a panel like a 2ftx2ft piece of plywood, not a simple 2x4) and place it against the front of the bumpers as a guide to align the distance marks.  

## Step 2: 
Add a button on the SmartDashboard for 'Reset Encoders'

## Step 3: 
Manually align the robot to the starting point and then reset the encoders.  Then, while leaving the robot disabled and noting the encoder tics (encoder distance) manually push the robot until the bumpers align with the wood held against the 5ft mark.  Record this distance.

Please consider the robot like you would a manual knee mill in the shop with backlash in the table.  try to not overshoot the distance mark when moving the robot.  Going backwards could effect your measurements.

## Step 4: 
Move the robot back to the start, reset and repeat the experiment at 2ft, 6ft, 8ft, and 10ft recording the distance at each point.

## Analysis.
Plot the know distance against these measurements and determine the slope of the line.  This slope should be the effective 'tics per ft'.  How does this number compare (in %) to the value you have currently in the RobotMap?

_What is the Encoder Calibration Constant? (in tics/ft, tics/in, and tics/m)_

Using this number, reverse the calculation for the wheel diameter.  Note that we KNOW that the encoder should give us 4096 tics/rev.  This should be a known hard number.  Therefore if we assume that number is fixed, PI of course is fixed and we have our measured tics/ft we should be able to calculate the effective wheel diameter!

_What is the Effective Wheel Diameter?_

# 2. Experiment #2 - Voltage Ramp Tuning, Data Logging, and Brick Wall Acceleration
This experiment will produce data that we will use for calculating a number of important Motion Profiling (MP) values.  It is also critical to helping to tune the robots voltage ramp and the gyro gain for driving straight.

## Step 1: Create/Verify the code.
Write a new command that will be ran for autonomous, it can be an extension to the "drive straight" autonomous command that you have already, or new.  It is up to you.

However, it should have the following characteristics:
* Make sure it does NOT use the linear acceleration code that I wrote.  It should call the motor set function directly.
* It should (initially) have no voltage ramp.  However make sure the parameter for the ramp time is configurable in RobotMap.  It would be ideal to be able to vary this number on the SmartDashboard directly.  This would eliminate having to edit and deploy the code for every value change.
* It should accelerate as a 'brick wall'.  You should start with the robot stopped, delay for about 2 seconds, and then set both motors to drive forward at at least 60% power, go for a short time (like another 2seconds) and then stop.  
* Include the code to use the gyro to correct for a straight path.  Don't worry too much about the value of gyro gain, we will tune it later in this experiment. 

This code WILL go fast and far.  Please note safety protocols and have sufficient area to run the test.  If you are testing  the test ( :-) ) in T-16 reduce the speed and time to a safe value, however the final experiment should be done as fast and far as possible.

## Step 2: Testing/Logging
Run this code a couple of times.  Record your observations.  Pay particular attention to any perceived wheel slip.

When you run this experiment keep an eye on the velocity readings on the SmartDashboard.  You might even want to set it to graph so that you can see the shape of the curve.  Record the maximum speed.  Is this reasonable?  What are the units?

This is called a 'brick wall' experiment because we are trying to understand the system response to a step input.  Using this data we can evaluate velocity, acceleration and tuning of the voltage ramp. 

### Logging.  Review the logging code and how it is called in Robot.java.  Could it be modified to save to a flash drive?  Are we saving the correct parameters for our testing?  If we are not connected to the FMS, how many files should be generated?

Now go into the logging code and make sure it is enabled.  Actually add a button to enable the logging to the SmartDashboard.  Run the experiment again.  Go into the web dashboard and (I believe) it is the second icon down on the left should allow you to access the file system.  Navigate to the path defined in the code for the log file and there should be a log generated from this last run.  Try to copy this file to the laptop.  You might have some permission issues in the copy.  Try to look this up on the internet (google is your friend) and see if you can get a solution.

Pull this file (a CSV file which means the the Values in the file are Separated by Commas :-)) into either Excel or Google Sheets.

We will be using this file for a number of the remaining experiments.  Keep it open.  Run this test multiple times and see if we save multiple files or have only one.  Also see if we can save the log from 3 different runs.

### Maximum Effective Velocity:
If you run the brick wall code and track the velocity reached in the free running portion of the code you can understand the maximum velocity and the headroom available for motion profiling.  If possible run this experiment at at least three different motor settings and determine the steady-state velocity due to input settings.  If you have enough room in the library to run a long distance, try to run this at full speed.  This should slip quite a bit.

Record our maximum velocity:

### Acceleration:
Look at the slope of the velocity curve at the beginning of the program.  This curve is our acceleration and for higher values of input power you can get a good estimate of the maximum acceleration.

Record our Max acceleration:

### Drivetrain Ramp Tuning:

During Motion Profiling the profile will set the speed and provide a ramp on its own.  However, during teleoperated period we need to let the TalonSRX handle the ramp directly.

## Step 3: Fix the code
Make sure that the ramp mode on/off are separate controls.  This will allow us to switch it on/off for autonomous.  Also make sure that the ramp rate is set as a variable from RobotMap.  It will also be useful to be able to change this variable during testing.

## Step 4: Understand the Robot's reaction to voltage ramp value
The input to the voltage ramp is in seconds from stop (v=0) to full voltage (v=12).  If we use our brick wall test we should easily see the voltage ramp and see its behavior.  Step through different setting for the ramp rate and note the behavior.  Try to calculate the best value that gives us a fast acceleration but not too fast (make sure it doesn't jump).

Record the best value for ramp:

Update the RobotMap to use this value.

# Experiment 3: Drive to Distance 

# Experiment 4: Effective Trackwidth (How wide is our robot?)

# Experiment 5: Maximum Velocity and Acceleration

# Experiment 6: Initial Motion Profile Learnings
Develop a straight line motion profile.  Drive forward 10ft and stop.