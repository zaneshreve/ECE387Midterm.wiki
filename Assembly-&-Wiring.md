# Project Aspects
There are two key aspects to this project: the remote control and the car itself. The remote features an Aruduino Uno, RF24 module, and two joysticks, making it less complex than the car. The car requires an Arduino Uno, RF24 module, a servo motor, and a DC motor connected via transistor H-bridge. 

## Remote & Remote Wiring
The assembly of the remote is fairly straightforward. The RF24 is connected to the Arduino's SPI pins, as well as pins 9 & 10 (as specified in my code). The joysticks both feature just three connections-VCC, ground, and either X or Y depending on the joystick. In my code, the joystick to control left/right motion connects the X pin to analog pin A0 on the Arduino, and the joystick to control front/back motion connects the Y pin to analog pin A1 on the Arduino.  
![Remote](https://github.com/zaneshreve/ECE387Midterm/blob/master/Pics/RemoteDiagram2.jpg)

## Car
The assembly of the car is where most of this project's headaches occurred. Initially, I attempted to "create" my own vehicle in the spirit of DIY. However, this proved incredibly challenging and as time was running out on the deadline for this project, I ended up purchasing a cheap RC car from Walmart for its wheels and chassis. I used the existing steering system on this car, but attached my own servo motor in order for steering to be adjusted according to the joystick. A lot of hot glue and duct tape allowed the servo's arm to be fitted to the steering apparatus, with favorable results.

![Steering](https://github.com/zaneshreve/ECE387Midterm/blob/master/Pics/Steering.jpg)  

I was able to use the exiting drive motor in the rear of the car, but scrapped the existing drive control of the car in favor of my transistor H-bridge. While the end result is not the world's prettiest car, the functionality is what is important.

## H-Bridge
A transistor H-bridge is a simple circuit that allows a DC motor to operate in both directions without rewiring any connections. It makes use of 4 transistors, 4 resistors, and two control wires. This configuration allows the control wires to "switch" alternating pairs of transistors, controlling the direction of the motor. Because DC motors are known to be large current draws in Arduino projects, an external battery is used with the H-bridge to supply voltage to the motor. 

This diagram shows the working of the H-bridge according to the control signals sent to the bridge, and the direction of the motor.  
![H-Bridge](https://github.com/zaneshreve/ECE387Midterm/blob/master/Pics/HBridge.gif)

Following this H-bridge, an additional transistor made use of the Arduino's PWM ability to act as a switch and control the speed of the motor. 

## Car Wiring
The RF24 module for the car attaches to the same SPI pins as does the module for the remote, but the two control pins are different; for the car, the RF24 attaches at pins 7 & 8. A servo motor (used for steering) is connected to the Arduino's 5V and ground pins, and attaches at pin 6. Pin 5 is used for PWM to control the speed of the DC motor, and pins 2 & 3 are used as controls for the H-bridge. The DC motor runs off of an external battery (9V), so that it doesn't interfere with the power circuitry/current consumption of the Arduino.
![Car Wiring](https://github.com/zaneshreve/ECE387Midterm/blob/master/Pics/CarDiagram.jpg)

## Project Evolution
As stated above, this project began as a foray into full DIY, but things went a bit south as it progressed. Firstly, early attempts at getting the code to work (even in simple tests and example sketches) proved fruitless. I was able to determine that the culprit was in one of the Arduino Uno clones I was using; the voltage regulator on this particular board was not able to supply both the 3.3 V needed for the RF24 and the 5 V needed for the servo motor, and so the RF24 was rendered useless. This was fixed by swapping out for a genuine Arduino with a more reliable regulation circuit, but set me back in terms of time.

Next, I underestimated the mechanical side of the project and hit a roadblock when it came to creating the actual car. Early attempts began with a cardboard chassis, cardboard wheels, chopstick axles, and drinking straws to house the chopsticks. The servo was pushed through a cut-out hole in the cardboard to control the front axle, and the DC motor was hot-glued onto the top of the chassis. The drive train consisted of a small, thin rubber band which strung between the motor and the axle below it.

As you might expect, this attempt got me nowhere fast. The motor could spin the axle in the proper way, but attaching wheels and setting the car on the ground proved to provide too much friction or torque for the motor to overcome. With this attempt foiled, and time running out of the project, I made a trip to Walmart and purchased the cheapest RC car I could find in hopes of using its chassis and wheels & axles. Getting this car torn apart, I saw that interfacing my H-bridge with the existing drive motor of the car wouldn't be a big problem, but interfacing with the existing steering system would be a challenge. The result, which can be seen above on this page, was a mess of hot glue and duct tape that connected the servo arm to the steering system.

With this more difficult part accomplished, I turned to look at the drive train, and realized that spinning the car's wheels wouldn't be so this. This time, though, it can be blamed on the cheapness of the car; small plastic gears connect the car's rear motor to its rear axle, but these gears slip and stick and even when the motor was supplied the proper logic to turn, the wheels wouldn't budge. In some cases, I could give the rear wheels a wiggle and the gear would finally catch and the wheels begin to move, but once motion was stopped or direction was changed, the sticking would occur again. This frustrating part of the project ultimately prevented me from finishing a complete, working car, but the functionality exists to spin a rear motor both forwards and backwards, so the electronic side of things proved to be correct.

