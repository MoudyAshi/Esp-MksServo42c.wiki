Welcome to the Esp-MksServo42c wiki!
This can be used for serial communication with the MKS Servo42C Driver.
This library uses software serial communication with the driver, the default baud rate is set to 57600 which was the maximum operatable rate.


To use the library:
Initiate it the servo by using the init function, the required arguments are the rx and tx ports, baud rate and address of the encoder use the dafualt values of 57600 and 0xE0, but can be passed as arguments.


There are functions to control all instructions of the driver:

rotationControl: controls number of rotations, speed and direction

sendServoSignal: used to set the driver

setParameters: used to set the PID, acceleration and torque values

constantControl: used to move with constant speed, stop, 

variableControl: controls number of pulses, speed and direction


In rotationControl and constantControl speed is set as a percentage of maximum speed.