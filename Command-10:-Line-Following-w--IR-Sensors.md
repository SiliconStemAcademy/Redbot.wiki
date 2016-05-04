#Command 10: Line Following w/ IR Sensors

Follow a line  
  
    
#  
    if(rightSensorCheck())
	    {
		    turnLeft(10);
		    delay(50);
		   
	    }
	    else if(centerSensorCheck() )
	     {
			    forward(70);
			    delay(50);
	    }
	    if(leftSensorCheck())
	    {
		    turnRight(10);
		    delay(50);
		    lastTurn = 2;
	    }
	    else if(centerSensorCheck() )
	    {
		    forward(70);
		    delay(50);
	    }
     }  