#LED Blink
    PROGRAMMING OBJECTIVES
    1. Use the mainFunction()
    2. Define function
    3. Define syntax
    4. Syntax of a function
  
######Demonstrate how to upload a code to the Redbot.  
  
    void mainFunction()
    {
        blink();
    }
  
#  
    void mainFunction()
    {
        blink(200);
    }
#  
    void mainFunction()
    {
        while(true)  //infinite while() loop
        {
            ledOn();      //turns led on
            delay(500);   //wait half a second (500ms)
            ledOff();     //turn led off
            delay(500);
        }
    }
  
mainFunction runs after user button D12 is pressed.