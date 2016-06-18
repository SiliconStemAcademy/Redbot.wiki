#Encoders

    void straightFwd( int speed, int distance)
	{
		int speedL = speed;
		int speedR = speed;
		encoderReset();
		rightFwd(speedR); leftFwd(speedL);  //start motors
		while(rightEncoderTicks < distance && leftEncoderTicks < distance) //wait until encoderTicks, this replaces our delay
		{
			if(rightEncoderTicks>leftEncoderTicks)
			{
				speedR = speedR - 25;
			}
			else if(rightEncoderTicks<leftEncoderTicks)
			{
				speedL = speedL - 25;
			}
			else
			{
				speedR = speed;
				speedL = speed;
			}
			rightFwd(speedR); leftFwd(speedL); 
                        checkEncoders();
		}			
		rightOff(); leftOff();
	}