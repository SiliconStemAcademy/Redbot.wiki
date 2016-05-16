#Command 11: Sensing Tilt and Angle w/ the Accelerometer
##How an Accelerometer works  
http://hackaday.com/2012/05/22/the-engineer-guy-explains-how-mems-accelerometer-chips-work/  
  
##Get raw accelerometer output into serial console    
  
##Use accelerometer to react to redbot being at certain angles  
    angleXZ();   //Returns the angle of the Redbot, nose up/down
    angleYZ();   //Returns the angle of the Redbot, barrel roll left/right
    checkAccelBump();   //returns true if accelerometer has exceeded threshold since last checked
    
    void accelBumperInterrupt() //Put commands in this function to trigger when accelerometer exceeds threshold  

##Usage  
    if( angleXZ() > 45 )
    {
        stop();
    }
    else
    {
        forward();
    }  

    