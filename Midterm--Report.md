**Background:**
Briefly speaking, an embedded system is a system working for certain special purpose, where the computer is fully encapsulated inside the device it controls. Usually, it is designed for specific applications. To have a better understanding of how to develop an embedded system, we start with making our first individual projects by including the principle of chip interface.

**Introduction:**
My project plan is to build a temperature controlled fan using “Arduino Uno R3” microcontroller. The basic function is that I would first set a temperature limit to be test. The fan will operate once the actual temperature is above that limit. To achieve this goal, I use three chips in my project. They are DHT11, LCD Character Display 16*2 and L293D respectively.

**DHT11:**
DHT11 is a basic digital temperature and humidity sensor. It uses a capacitive humidity sensor and a thermistor to measure the surrounding air. The DHT11 has three lines. One is for ground, one is for 5v power supply and one single data line. Through DHT11, I am able to collect the data of the external environment temperature. Then through the "Arduino Uno R3" microcontroller, the analyzed and processed data will be sent to the LCD liquid crystal display. 
![](http://domoticx.com/wp-content/uploads/DHT11-Arduino-schema.jpg)

**LCD Character Display 16*2:**
LCD screen is an electronic display module. A 16*2 LCD display is very basic module and is very commonly used in various devices and circuits. I use this chip to display the value of the temperature collected by the DHT11 sensor. It has parallel ports to control several pins at the same time. Below is how I connect the LCD to “Arduino Uno R3”. Left sides are pins of LCD and right sides are pins of “Arduino Uno R3”.
VSS: A pin that connects to GND
VDD---A pin that connects to 5v power supply
VO---A pin that connects to a 10k potential to adjust the contrast of LCD 16*2
RS---A pin that connects to Pin13 of “Arduino Uno R3” to write data to the LCD’s memory.
E---A pin that connects to Pin11 of “Arduino Uno R3”. It is an enabling pin that, when supplied with low-level energy, causes the LCD module to execute relevant instructions.
D4 to D7---Pins that read and write data connected to pin5 to pin2 of “Arduino Uno R3”.
A and K---Pins that control the LED backlight connected to 220Ωresistor and GND respectively. Below is a sample building circuit.

![](http://api.ning.com/files/i8lDbHwHcLlJttcy7IVol2EaC3DkYlrn4AZqj9xNOFrqcSMdqvqvKD8d0v64*zLbYH3pMbs0lXueXqwkJQ4a0mBPSI1SGU8T/LCD_bb.png)


**L293D:**
L293D is an H bridge motor driver which can independently control two DC motors. In my project I would apply one DC motor. I just use the left-side pins of L293D to connect my DC motor. The other side pins can be connected to another DC motor but not necessarily in my project. L293D has two pins Vcc1 and Vcc2 for power supply. Vcc2 is used to supply power for the motor and Vcc1 is used to supply power for the chip. Since I just use one small DC motor, I connect both pins to 5v power supply. For going further, I can connect Vcc2 to an external power supply if I apply a more powerful motor. 
I use a low-power-supply DC motor to represent the rotating fan. Its rotating speed is 13000 RPM, which is pretty fast than I expected. I would attach fan leaves onto the little stick of the motor as a fan model.Below is a sample building circuit.
![](http://www.sunfounder.com/js/edit/attached/image/dc%20motor%20sche.png)

**Code and Explanation:**
#include <DHT.h>    
#include <LiquidCrystal.h>
#define DHTPIN 8   
#define DHTTYPE DHT11 
DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal lcd(13, 11, 5, 4, 3, 2);
const int motorIn1 = 6;  
const int motorIn2 = 7; 
int value=150;
void setup() {
pinMode(motorIn1,OUTPUT);  
pinMode(motorIn2,OUTPUT);  
Serial.begin(9600);
lcd.begin(16, 2);
dht.begin();
}
void loop() {
float t = dht.readTemperature();
if (isnan(t)) {
  Serial.println("Failed to read from DHT");
  }
else {
  lcd.setCursor(0,0);
  lcd.print("Temp=");
  lcd.print(t);
  lcd.print(" *C");
  delay(500);
 }
  if (t>25){
  value=150;
  clockwise(value); 
  delay(500);  
  }
else{
  value=0;
  clockwise(value); 
}
}
void clockwise(int Speed)
{
  analogWrite(motorIn1,Speed);  
  analogWrite(motorIn2,0);  
}
Basically, to test my project, I would use my finger to touch the DHT11 sensor. By means of the touch, the values are clocked out over the single data line of DHT11. I set the temperature limit to 25℃ for the convenience of demo. Once the actual temperature value is greater than 25℃, the DC motor will start to rotate at a constant speed. Else, the DC motor will just stop.

**Demo:**
My demo link is https://www.youtube.com/watch?v=wxk6_J8EzM8. Since the DHT11 sensor is really sensitive, the temperature value always jumps quickly. 

**Cost(in dollars):**
Arduino Uno R3 is 16.75. DHT11 is 7.99. Sunfounder Project Super Starter Kit is 35.99. The Total is 60.73.
The Sunfounder Project Super Starter Kit I got has already included the L293D chip, one DC motor and many other basic materials for circuit building, even the fan leave. This kit looks pretty good for my project.

**Application:**
The most common application of this temperature controlled fan is cooling fan. Cooling fan is an important part of thermal management for high-power chips, such as CPUs, FPGAs and GPUs. It can dramatically reduce the heat of a high –speed chip to protect the computer system.

![](https://asktechdiva.files.wordpress.com/2010/07/aw.jpg)

In summary, my project works well and pretty straight forward. But there still exists some problems that cannot be ignored. First, my project has nothing to do with the humidity value, so the DHT11 sensor might not be the best choice. Maybe I can use other kind of chips instead, such as LM35, which is just a temperature sensor and is cheaper than DHT11. During the demo, as I said, the temperature value jumps quickly, so the system is not that stable as I expected. When building the circuit, the LCD display is hard to be fixed. I have to use my finger to stick the cables and LCD strictly in case of poor contact. In the further, I would improve my project plan and avoid these problems as far as possible.

**References:**

1.http://www.sunfounder.com/index.php?c=case_incs&a=detail_&id=95&name=super%20kit

2.http://www.geeetech.com/wiki/index.php/Electric_thermometer_by_using_DHT11_sensor_module
