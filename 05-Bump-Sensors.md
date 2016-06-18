#05 Bump Sensors
    PROGRAMMING OBJECTIVES
    1. Understand Bump Sensors
    2. if/else
    3. boolean logic
    4. infinite while loop

#####How it works

    functions:
#####Turn LED on w/ bump sensor
    void mainFunction()
	{
		while(true)
		{
			checkBumpSensor();
			if(rightBumpSensor == true)
			{
				ledOn();
			}
			else
			{
				ledOff();
			}
		}
		
	}
#####Boolean Logic
    void mainFunction()
	{
		while(true)
		{
			checkBumpSensor();
			if(rightBumpSensor == true && leftBumpSensor == true)
			{
				ledOn();
			}
			else
			{
				ledOff();
			}
		}
		
	}
#####Intelligent free roam
    void mainFunction()
	{
		while(true)
		{
			
			if(rightBumpSensor == true || leftBumpSensor == true)
			{
				reverse(400);
				right(400);
			}
			else
			{
				forward(400);
			}
			
		}
	}
#
void mainFunction()
	{
		while(true)
		{
			
			if(rightBumpSensor == true )
			{
				reverse(400);
				left(400);
			}
			else if(leftBumpSensor == true )
			{
				reverse(400);
				right(400);
			}
			else
			{
				forward(400);
			}
			
		}
	}
####CHALLENGE: Go around the object
    Write a program that drives the robot forward until it bumps the box. 
    When it bumps the box it should go around the   box.  
#
    void mainFunction()
	{
		while(true)
		{
			while(rightBumpSensor == false && leftBumpSensor == false)
			{
				drive(20);
			}
			turnLeft(200);
			drive(400);
			turnRight(200);
			drive(2000);
			turnRight(200);
			drive(400);
			turnLeft();
		}
		
	}