#Command 08: Advanced Movement w/ Encoders
#####All of your functions will use these variables. Put them at the top to make them "Global"
    int countsPerRev = 192;   // 4 pairs of N-S x 48:1 gearbox = 192 ticks per wheel rev   
    float wheelDiam = 2.56;  // diam = 65mm / 25.4 mm/in
    float wheelCirc = PI*wheelDiam;  // Redbot wheel circumference = pi*D  
#####Use this function to make Redbot move a certain distance in inches (perfect distance competition)
    void driveInches(int distance, int motorPower)
    {
	long rCount = 0;
	long targetCount;
	float numRev;
	
	numRev = distance / wheelCirc;  // calculate the target # of rotations
	targetCount = numRev * countsPerRev;    // calculate the target count
	
	encoder.clearEnc(BOTH);    // clear the encoder count
	delay(100);  // short delay before starting the motors.
  
	motors.drive(motorPower);  // start motors 

	while ((rCount < targetCount))
	{
		// while the right encoder is less than the target count wait -- this is a holding loop.
		rCount = encoder.getTicks(RIGHT);
		
		motors.drive(motorPower);
	
		delay(50);  // short delay to give motors a chance to respond.
	}
	// now apply "brakes" to stop the motors.
	motors.brake();  
    }
	        
  
#####Use this function to make the redbot turn a certain amount in degrees. (redbot as seconds hand competition)  
    void turnDegrees(float degrees, int motorPower)
    {
        float wheelbase = 6.181;
        float turnCircumfrence = wheelbase*PI;
       unsigned long rCount = 0;
       unsigned long lCount = 0;
        long targetCount;
        float numRev;

    numRev = 2.27 * (degrees/360);  //OLD CODE: (((degrees/360)*turnCircumfrence)/wheelCirc);
    targetCount = numRev * countsPerRev;    // calculate the target count

    encoder.clearEnc(BOTH);    // clear the encoder count
    delay(100);  // short delay before starting the motors.

    motors.pivot(motorPower);  // start motors 

    while ((rCount < targetCount)||(lCount < targetCount))
    {
         // while the right encoder is less than the target count wait -- this is a holding loop.
        rCount = abs(encoder.getTicks(RIGHT));
        Serial.println(encoder.getTicks(RIGHT));
        lCount = abs(encoder.getTicks(LEFT));

        motors.pivot(motorPower);

        delay(50);  // short delay to give motors a chance to respond.
    }
    // now apply "brakes" to stop the motors.
    motors.brake();
    }  
  
#####Make Redbot move in a straight line by using the encoders to self compensate for irregularities in the motors.  
    
 
    void driveStraight(float distance, int motorPower)
    {
      long lCount = 0;
      long rCount = 0;
      long targetCount;
      float numRev;
    
      // variables for tracking the left and right encoder counts
      long prevlCount, prevrCount;
      long lDiff, rDiff;  // diff between current encoder count and previous count
    
      // variables for setting left and right motor power
      int leftPower = motorPower;
      int rightPower = motorPower;
    
      // variable used to offset motor power on right vs left to keep straight.
      int offset = 5;  // offset amount to compensate Right vs. Left drive
    
      numRev = distance / wheelCirc;  // calculate the target # of rotations
      targetCount = numRev * countsPerRev;    // calculate the target count
    
      encoder.clearEnc(BOTH);    // clear the encoder count
      delay(100);  // short delay before starting the motors.
      
      motors.drive(motorPower);  // start motors 
    
      while (rCount < targetCount)
      {
        // while the right encoder is less than the target count wait -- this is a holding loop.
        lCount = encoder.getTicks(LEFT);
        rCount = encoder.getTicks(RIGHT);
    
        motors.leftDrive(leftPower);
        motors.rightDrive(rightPower);
    
        // calculate the rotation "speed" as a difference in the count from previous cycle.
        lDiff = (lCount - prevlCount);
        rDiff = (rCount - prevrCount);
    
        // store the current count as the "previous" count for the next cycle.
        prevlCount = lCount;
        prevrCount = rCount;
    
        // if left is faster than the right, slow down the left / speed up right
        if (lDiff > rDiff) 
        {
          leftPower = leftPower - offset;
          rightPower = rightPower + offset;
        }
        // if right is faster than the left, speed up the left / slow down right
        else if (lDiff < rDiff) 
        {
          leftPower = leftPower + offset;  
          rightPower = rightPower - offset;
        }
        delay(50);  // short delay to give motors a chance to respond.
      }
      // now apply "brakes" to stop the motors.
      motors.brake();  
    }

  


