#Command 05: Chaining Commands
    cmd.Add("program",program);
  
    void program(int arg_cnt, char **args)
    {
    	cmd.parse("song");
    	cmd.parse("blank");
    	cmd.parse("help");
    }