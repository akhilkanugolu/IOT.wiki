**Components/ Hardware Required:**

Three different LED’s (Red, Yellow, Green)

Three Resistors of same value (340 ohms)

Connecting wires

Breadboard (for circuit connection)

Elegoo UNO Board

Connector (to connect from Arduino board to PC)

PC installed with Arduino Software

**Video Link:** https://www.youtube.com/watch?v=3jGbFvK4bCY


**Circuit Diagram : **
![](https://github.com/akhilkanugolu/IOT/blob/master/ICP1/Documentation/Circuit%20Connection.jpg)

**Working:** 

Below are the steps involved for circuit connection

Take the breadboard, 3 different LED’s, 3 resistors.
Connect the positive end of Green LED to one end of resistor; the other end of resistor is connected to the 3rd pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.


Connect the positive end of Red LED to one end of resistor; the other end of resistor is connected to the 4th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.


Connect the positive end of Yellow LED to one end of resistor; the other end of resistor is connected to the 5th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.


Connect the ground pin of Arduino board to the breadboard ground with the help of connecting wire.
Similarly, connect the VCC or power supply of 5V from Arduino board to the positive end of the breadboard with the help of connecting wire.


Connect the Arduino board to PC with the help of USB connector for program compilation and output display. Program code is written defining the required inputs and outputs in the Arduino software. Run the code to check for the errors. Once compilation is completed, upload the code into Arduino board to check for output. Output: Red LED starts blinking first. After few seconds RED LED turns off and yellow LED blinks. Then after yellow LED turns off and green LED will start blinking. This process continues.

**Output:**
![](https://github.com/akhilkanugolu/IOT/blob/master/ICP1/Documentation/Output%201.jpg)
![](https://github.com/akhilkanugolu/IOT/blob/master/ICP1/Documentation/Output%202.jpg)
![](https://github.com/akhilkanugolu/IOT/blob/master/ICP1/Documentation/Output%203.jpg)