#Command 10: IR Sensor Read
Read a raw IR sensor reading into the serial console.  

    void ir_read()
    {
        Serial.println(sensorC.read());
    }  

The IR sensor senses the difference between light and dark colored objects. It does this by shining an infrared light and measuring how much light is reflected back to the sensor. Light colored, highly reflective objects return low numbers. Dark colored, non reflective objects return high numbers.    