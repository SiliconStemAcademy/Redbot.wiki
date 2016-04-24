#Command 05: Movement w/ Inputs
  
    void forward2(int speed, int time)
    {
    	motors.drive(speed);
    	delay(time);
    	motors.coast();
	
    }
#
     void forward2(int arg_cnt, char **args)
     {
          int time = args[1];
          motors.drive(100);
          delay(time);
          motors.coast();
     }
  