#Command 07: Serial Monitor Chaining

    void programSerial(int arg_cnt, char **args)
    {
	    for (int i=1; i<arg_cnt; i++)
	    {
		    cmd.parse(args[i]);
	    }
  
    }