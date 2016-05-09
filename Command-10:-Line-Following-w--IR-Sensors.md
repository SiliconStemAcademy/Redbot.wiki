#Command 10: Line Following w/ IR Sensors

###Reading the Sensor

  
###Edge Avoidance
    void loopAfterButtonPress()
    {
    	if(centerSensorRead()>900 || rightSensorRead()>900 || leftSensorRead()>900 )
    	{
     		turnRight(180);
    		forward(100);
    	}
    	forward(100);
    }
  
  
      
###Follow a line
    void loopAfterButtonPress()
    {
    	if(centerSensorRead()>900 )
    	{
    		forward(70);
    	}
     	else if(rightSensorRead()>900)
    	{
    		turnRight(5);
    		delay(50);	    
    	}
    	else if(leftSensorRead()>900)
    	{
    		turnLeft(5);
    		delay(50);
    	}
    	else
    	{
     		forward(70);
    	}
    }