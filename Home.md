Welcome to the ECE387Midterm wiki!
# Midterm Proposal
My design for the midterm is an automatic temperature-control fan system which is sensitive to temperature detection and display functions.
It uses "Arduino Uno R3" microcontroller as a control center. Through the temperature sensor(I plan to use DHT11, which is an Arduino compatible Analog Temperature & Humidity Sensor), we're able to collect the data of the external environment temperature. Then through the "Arduino Uno R3" microcontroller, the analyzed and processed data will be sent to the LCD liquid crystal display. All these staff will be connected in one circuit. Finally, I would be able to drive the fan operation and at the same time, the display will show the specific temperature and the speed of the fan.

The most interesting part of my design would be making the fan speed automatically change within the variable temperature.
First I would set upper and lower temperature limits and then make the fan automatically adjust its speed according to the external environment temperature to achieve "higher temperature, greater wind power; lower temperature,weaker wind power" . The performance of the system would be stable and controlled accurately.

Basically, I would use two chips which are exactly the temperature sensor and the LCD display. I would use a servo motor to represent the rotational fan. The other things like fan leaves and stand would be D.I.Y.. To test the fan, I would use my finger to touch the temperature sensor and leave it to change the temperature degree.

[Key words] Arduino Uno R3; temperature sensor; fan