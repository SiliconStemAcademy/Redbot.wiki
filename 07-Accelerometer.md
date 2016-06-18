#Accelerometer
#####How it Works
#####Stop On Ramp
	void mainFunction()
	{
		checkAccel();
		while(accelerometerNoseAngle < 0.5)
		{
			drive();
		}
		leftStop(); rightStop();
		delay(100);
	}