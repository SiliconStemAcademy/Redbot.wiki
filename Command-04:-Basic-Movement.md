#Command 04: Basic Movement  
    RedBotMotors motors; //put this at the top of your code

    cmd.Add("forward",forward);    //this goes in your void setup()

    void forward(int arg_cnt, char **args)
    {
	    motors.drive(100);
	    delay(1000);
	    motors.coast();
    }
  
    void reverse(int arg_cnt, char **args)
    {
	    motors.drive(-100);
	    delay(1000);
	    motors.coast();
    }
  
    void left(int arg_cnt, char **args)
    {
	    motors.pivot(100);
	    delay(1000);
	    motors.coast();
    }
  
    void right(int arg_cnt, char **args)
    {
	    motors.pivot(-100);
	    delay(1000);
	    motors.coast();
    }
  