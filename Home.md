# nRF24L01+ Remote Control Car

## About

As my midterm project for ECE387, I chose to make use of two nRF24L01+ (RF24) radio transceiver modules in order to create a remote control car. The remote features dual joysticks to control the car's forward/backward and steering movements, and the car itself features a DC motor as a drive train and a servo motor-controlled steering system. The RF24 modules allow for quick, simple communication between the remote and car, and each module is controlled by an Aruduino Uno.

## Components Used
### RF24
The nRF24L01+ can operate as both a transmitter and receiver, making it versatile and perfect for this sort of project. The modules operate at a working frequency of 2.4 GHz. More about the RF24 can be found [here](https://github.com/zaneshreve/ECE387Midterm/wiki/RF24).
### Joysticks
Two analog joysticks are used to capture the forward/backward and steering movements of the car's desired direction. Each joystick works as a dual-axis return-to-center potentiometer. Because it was desired to have two joysticks, one for speed control and one for steering, only one axis was used per joystick. The joysticks connect to Vcc and ground, and return a voltage between the two that can be read by the Arduino's analog input pins. To see how these joysticks were wired, see the wiring connections shown [here](https://github.com/zaneshreve/ECE387Midterm/wiki/Circuit-Wiring).
### Motors
Both a DC motor and a servo motor are used to propel the car and control its direction.
