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

## Step 2: Add a button on the SmartDashboard for 'Reset Encoders'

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

