# About the Code

The Arduino source code for this project is fairly simple, once the RF24 library is understood. More on this library can be found [here](https://github.com/zaneshreve/ECE387Midterm/wiki/RF24#library-used). Two different Arduino codes are required, one for the remote and a different one for the car itself. The differences in these two sets of code can be seen in how they use the RF24 module (as either a receiver or transmitter), and how they interact with peripheral hardware (motors and joysticks).  A similarity between the two sets of code exists in the pipe addressing; this is crucial in ensuring that the receiver module is "listening" to the same pipe that the transmitter has written to.

## Libraries
Two libraries are used in the final version of this project -- Arduino's built-in SPI library and WHOSE?'s RF24 library. 