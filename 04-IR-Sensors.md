#IR Sensors
#####How it Works
#####Reading IR Sensor
#####Edge Avoidance
    void mainFunction()
	{
		int threshold = 600;
		while(true)
		{
                        checkIR();
			if(irLeft < threshold && irRight < threshold)
			{
				forward(50);
			}
			else
			{
				reverse(200);
                                left(200);
			}
		}
	}
#####Line Following  
    void mainFunction()
	{
		int threshold = 600;
                int speedL = 80; //introduce speed
                int speedR = 80; 
		while(true)
		{
                        leftFwd(speedL); rightFwd(speedR);
                        checkIR();
                        if(irCenter > threshold)
                        {
                            speedL = 80;
                            speedR = 80;
                        }
                        else
                        {
			        if(irLeft > threshold && irRight < threshold)
			        {
			    	    speedR = speedR + 25;
			        }
			        else if(irRight > threshold && irLeft < threshold)
			        {
		    	    	    speedL = speedL + 25;
			        }
                         }
		} 
	}
#####Line Following Race