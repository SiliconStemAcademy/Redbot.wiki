#Command 09: Obstacle Avoidance and Navigation w/ Touch Sensors
###Redbot turns around when bump sensors are pressed.

    void bumperAvoid()
    {
        motors.drive(100);
        if (bumperL.read() == true) // left side is bumped/
        { 
            reverse();    // backs up
            right();  // turns
        }

        if (bumperR.read == true) // right side is bumped/
        { 
            reverse();   // backs up
            left();  // turns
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