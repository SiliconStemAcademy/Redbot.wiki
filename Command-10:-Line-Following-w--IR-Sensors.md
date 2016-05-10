#Command 10: Line Following w/ IR Sensors

###Reading the Sensor  
Read a raw IR sensor reading into the serial console.  

    void ir_read()
    {
        Serial.println(sensorC.read());
    }  

The IR sensor senses the difference between light and dark colored objects. It does this by shining an infrared light and measuring how much light is reflected back to the sensor. Light colored, highly reflective objects return low numbers. Dark colored, non reflective objects return high numbers.
  
  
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