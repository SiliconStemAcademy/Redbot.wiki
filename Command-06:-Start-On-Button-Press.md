#Command 06: Start On Button Press
    RedBotButton button; //Add this to the top of your code. Below RedBotMotors.

    void loop()
    {
    	while(button.read()==false)  //poll while we're not pressing the button
    	{
    		cmd.Poll();	
    	}
      	cmd.parse("program");  //run this when we do press the button
    }