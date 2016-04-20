#Command 07: Display Arguments
    cmd.Add("display_args",display_args);
    
    void arg_display(int arg_cnt, char **args)
    {
      for (int i=0; i<arg_cnt; i++)
      {
        Serial.print("Arg ");
        Serial.print(i);
        Serial.print(": ");
        Serial.println(args[i]);
      }
    }