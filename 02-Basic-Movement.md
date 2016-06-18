#Basic Movement
    functions: rightFwd(), rightOff(), rightRev() leftFwd(), leftOff(), leftRev(), delay()  
#####Use these functions to define forward(), reverse(), left(), and right()

    void forward()
    {
        rightFwd();
        leftFwd();
        delay(500);
        rightOff();
        leftOff();
    }
#  
    void reverse()
    {
        rightRev();
        leftRev();
        delay(500);
        rightOff();
        leftOff();
    }
#
    void left()
    {
        rightFwd();
        leftRev();
        delay(500);
        rightOff();
        leftOff();
    }
#
    void right()
    {
        rightRev();
        leftFwd();
        delay(500);
        rightOff();
        leftOff();
    }