#Command 04: Basic Movement  
    cmd.Add("forward",forward);  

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
  