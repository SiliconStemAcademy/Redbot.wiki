#Buzzer
#####Demonstrate the speed of the processor and necessity of delay()
    void mainFunction()
	{	
		tone(pitch);  //make a sound by repeating this line of code
	}
	
#   
	void mainFunction()
	{
		mybuzzerSound();
	}
    
	void myBuzzerSound()
	{
		tone(200); delay(600);
		tone(400); delay(600);
		tone(500); delay(600);
		tone(200); delay(600);
	}