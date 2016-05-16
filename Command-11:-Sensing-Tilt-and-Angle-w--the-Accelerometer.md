#Command 11: Sensing Tilt and Angle w/ the Accelerometer  
##Lesson
    1.How an accelerometer works video
    2.Reading accelerometer data in serial console
    3.Using accelerometer Functions
    4.Challenge: Stop on ramp  

###How an Accelerometer works  
    http://hackaday.com/2012/05/22/the-engineer-guy-explains-how-mems-accelerometer-chips-work/      
###Accelerometer Functions 
    angleXZ();   //Returns the angle of the Redbot, nose up/down
    angleYZ();   //Returns the angle of the Redbot, barrel roll left/right
    checkAccelBump();   //returns true if accelerometer exceeds threshold since last check
    
    void accelBumperInterrupt() //Function triggers when accelerometer exceeds threshold  

###Usage  
    if( angleXZ() > 45 )
    {
        stop();
    }
    else
    {
        forward();
    }  

    