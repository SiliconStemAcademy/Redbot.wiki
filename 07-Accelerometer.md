#Accelerometer
#####How it Works
#####Stop On Ramp
	void mainFunction()
	{
		checkAccel();
		while(accelNoseAngle < 0.5)
		{
			drive();  //leftFwd(); rightFwd();
		}
		leftOff(); rightOff();
		delay(100);
	}