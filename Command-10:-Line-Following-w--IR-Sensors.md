#Command 10: Line Following w/ IR Sensors

Follow a line  
  
    int lastTurn;
    void loopAfterButtonPress()
    {
	    if(centerSensorCheck() )
	    {
		    forward(70);
		    delay(50);
	    }
	    else if(rightSensorCheck())
	    {
		    turnLeft(10);
		    delay(50);
		    lastTurn = 1;
	    }
	    else if(leftSensorCheck())
	    {
		    turnRight(10);
		    delay(50);
		    lastTurn = 2;
	    }
	    else
	    {
		    if(lastTurn==1)
		    {
			    turnLeft(6);
		    }
		    if(lastTurn==2)
		    {
			    turnRight(6);
		    }
	    }
    }
  
#  
    if(rightSensorCheck())
	    {
		    turnLeft(10);
		    delay(50);
		     lastTurn = 1;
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