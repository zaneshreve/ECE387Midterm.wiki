# About the Code
The Arduino source code for this project is fairly simple, once the RF24 library is understood. More on this library can be found [here](https://github.com/zaneshreve/ECE387Midterm/wiki/RF24#library-used). Two different Arduino codes are required, one for the remote and a different one for the car itself. The differences in these two sets of code can be seen in how they use the RF24 module (as either a receiver or transmitter), and how they interact with peripheral hardware (motors and joysticks).  A similarity between the two sets of code exists in the pipe addressing; this is crucial in ensuring that the receiver module is "listening" to the same pipe that the transmitter has written to.

## RemoteCode
The Arduino source code for the remote side of this project (RemoteCode.ino) can be viewed [here](https://github.com/zaneshreve/ECE387Midterm/blob/master/RemoteCode.ino), and found in the master branch of the Code section of this repository. The code is fairly simple; it begins by importing the necessary libraries and instantiating a global RF24 object. Global variables are created for the RF24's address and an integer data array to hold information. In the setup() function, the RF24 is "turned on" with the begin() method, and a communication channel is specified. The openWritingPipe() function call specifies that the module will be in transmitter mode.

In the loop() function, Arduino's analogRead() function is used to capture the voltage outputted by the joysticks as an integer value between 0 and 1023. These values are stored in the data array, then transmitted by the write() function. It should be noted that write() accepts two parameters - a reference to the variable to transmit, and an integer specifying the size of that data. In my case, Aruduino's built-in size() function allowed me to easily send my int array data[] with the following command:  
radio.write(&data, size(data));

## CarCode


## Libraries
A total of 3 libraries are used in the final version of this project - Arduino's built-in SPI and Servo libraries and Github user TMRh20's optimized fork of Github user maniacbug's RF24 library. The use of these libraries, especially the RF24 library (which wraps the SPI library and hides all instances of it) allows for a large amount of simplicity in the code, and hides all of the "grunt work" of register manipulation and SPI communication.