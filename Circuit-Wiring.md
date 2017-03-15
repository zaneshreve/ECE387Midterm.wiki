# Wiring & Assembly
There are two key aspects to this project: the remote control and the car itself. The remote features an Aruduino Uno, RF24 module, and two joysticks, making it less complex than the car. The car requires an Arduino Uno, RF24 module, a servo motor, and a DC motor connected via transistor H-bridge. 

## Remote
The assembly of the remote is fairly straightforward. The RF24 is connected to the Arduino's SPI pins, as well as pins 9 & 10 (as specified in my code). The joysticks both feature just three connections-VCC, ground, and either X or Y depending on the joystick. In my code, the joystick to control left/right motion connects the X pin to analog pin A0 on the Arduino, and the joystick to control front/back motion connects the Y pin to analog pin A1 on the Arduino.  
![Remote](https://github.com/zaneshreve/ECE387Midterm/blob/master/RemoteDiagram.jpg)