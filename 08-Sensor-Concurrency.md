#Sensor Concurrency
#####Running all sensors at once
    void mainFunction()
	 {
		 while(true)
		 {
			for(int i=0; i<3; i++) //check the sensors and add up rankings 3 times before action
			{ 
				checkEncoders();       //These lines check all my sensors "at the same time"
				checkBump();
				checkIR();
				checkAccel();

				if(too many ticks)             //these conditions effect whether the bot should keep moving or not
				{
					stop++
					encoderReset();     //we need to reset the encoder even if we dont stop
					
				}
				else
				{
					if(right>left)
					{
						adjustSpeedLeft++
					}
					else if(left<right)
					{
						adjustSpeedRight++
					}
				}
				
				if(IRR || IRL) 
				{
					if(IRR)
					{
						turnRight++;
					}
					if(IRL)
					{
						turnLeft++;
					}
				}
				else
				{
					if(IRC)                 
					{
						forward++;
					}
				}
					
				
						
			}
		
			if(accel > 0.5) //this line checks to see if the bot is tilted, this takes precedent over everything else
			{
				stopMotors();
				delay(100);
			}
			else if(bumpers == true)   //the bumpers override all other movement so goAroundObject is executed here
			{
				goAroundObject();
			}
			else  //if accelerometer isn't triggered execute the top action from the list
			{
				bubbleSortActionList();     //sort the actions according to highest ranking 
				executeRankedAction();         //execute one action from the list	
				resetSensorRanks();
			}
		}
		 
	 }

#####Final Challenge  
Follow the line, go around the obstacle, and stop on the ramp  
        void mainFunction()
	{
		while(accelNoseAngle < 0.5)
		{
			if(rightBumpSensor == false && leftBumpSensor == false)
			{
				lineFollow();
			}
			else
			{
				myBuzzerSound();
				goAroundObject();
			}
			checkAccel();
		}
	}