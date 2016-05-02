#Command 09: Obstacle Avoidance and Navigation w/ Touch Sensors
###Redbot turns around when either bump sensors is pressed.
    void loopAfterButtonPress()
    {
	    if(rightBumperPressed()||leftBumperPressed())
	    {
		    reverse(100);
		    turnRight(180);
	    }
	    else
	    {
		    forward(150);
		
	    }
    }
  
####Challenge 1: Make redbot drive forward and stop when it bumps something
Review:  
-What do the wheel encoders do?  
-Why does the Redbot not travel in a straight line without them?  
Copying turnDegrees function:  
-Where do I add a new command to the Redbot?  
-Where do I put the command to make it run?  
Bump Sensors:
-What do they do? Send Redbot a signal when they are pressed.  
-Code 1: if(bumperL.read() == true || bumperR.read() == true ) turn(-180) else driveForward  
Challenge students to see if they can make code 1 stop instead of turning around  
-Code 2: while(bumperL.read() == false || bumperR.read() == false) driveForward else motorsStop  
-Code 3: if(bumperL.read() == true) turnRight   if(bumperR.read() == true) turnLeft   else driveForward