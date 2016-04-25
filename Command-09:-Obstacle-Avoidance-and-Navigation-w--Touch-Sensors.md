#Command 09: Obstacle Avoidance and Navigation w/ Touch Sensors
###Redbot turns around when bump sensors are pressed.

    void bumperAvoid()
    {
        motors.drive(100);
        if (bumperL.read() == true) // left side is bumped/
        { 
            reverse();    // backs up
            right();  // turns
        }

        if (bumperR.read == true) // right side is bumped/
        { 
            reverse();   // backs up
            left();  // turns
        }
    }