# About the Code

The Arduino source code for this project is fairly simple, once the RF24 library is understood. More on this library can be found [here](https://github.com/zaneshreve/ECE387Midterm/wiki/RF24#library-used). Two different Arduino codes are required, one for the remote and a different one for the car itself. The differences in these two sets of code can be seen in how they use the RF24 module (as either a receiver or transmitter), and how they interact with peripheral hardware (motors and joysticks).  A similarity between the two sets of code exists in the pipe addressing; this is crucial in ensuring that the receiver module is "listening" to the same pipe that the transmitter has written to.

## RemoteCode
The Arduino source code for the remote side of this project (RemoteCode.ino) can be downloaded [here](https://github.com/zaneshreve/ECE387Midterm/blob/master/RemoteCode.ino), and found in the master branch of the Code section of this repository. 

## Libraries
A total of 3 libraries are used in the final version of this project - Arduino's built-in SPI and Servo libraries and Github user TMRh20's optimized fork of Github user maniacbug's RF24 library. The use of these libraries, especially the RF24 library (which wraps the SPI library and hides all instances of it) allows for a large amount of simplicity in the code, and hides all of the "grunt work" of register manipulation and SPI communication.