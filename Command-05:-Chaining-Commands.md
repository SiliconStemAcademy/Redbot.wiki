#Command 05: Chaining Commands
    cmd.Add("program",program);
  
    void program(int arg_cnt, char **args)
    {
    	char **welcome;
    	welcome[1] = "kitten";
    	welcome[2] = "mitten";
    	cmd.parse("song");
    	cmd.parse("blamk");
    	cmd.parse("help");
    }