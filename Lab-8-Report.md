Welcome to the BAE305-SP26-Lab8 wiki!
# Laboratory 8 - Take Control: The PID Feedback Controller
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 04/06/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak
* Patrick Faust

# Introduction
The purpose of this laboratory exercise was to develop a robotic control system capable of maintaining a specified distance from an object using feedback control. This was accomplished using an ultrasonic distance sensor as the measurement device and DC motors as actuators.

The system was enhanced by implementing a proportional-integral-derivative (PID) controller, which continuously adjusts motor output based on the difference between the desired distance (setpoint) and the measured distance. As described in the lab, the PID controller improves system responsiveness and stability by combining proportional, integral, and derivative effects.

During the lab, a remote-control robot system was modified to incorporate distance sensing and automatic stopping behavior. The outcome was a robot capable of responding dynamically to its environment by stopping or adjusting movement based on proximity to an object.

# Methods / Tests
## Equipment Used
* Arduino RedBoard
* HC-SR04 Ultrasonic Sensor
* TB6612FNG Motor Driver
* Two DC Motors
* Breadboard and jumper wires
* Arduino IDE

## System Overview
The system consists of three main components:

* Sensor (Ultrasonic Sensor)
> * Measures distance using sound waves

* Controller (Arduino + PID logic)
> * Processes distance and determines response

* Actuator (Motors)
> * Moves robot forward/backward

This follows a feedback control loop, where:

Measured distance → compared to desired distance
Error → used to adjust motor speed

## Code Structure and Functionality

### 1. Sensor Measurement Section

duration = pulseIn(echoPin, HIGH);

distance = (duration * .0343) / 2;

Function:
* Sends ultrasonic signal and calculates distance
* Converts time into distance using the speed of sound

### 2. Serial Input Control System

botDirection = Serial.readStringUntil(' ');

speed = Serial.readStringUntil(' ');

Function:
* Allows the user to control the robot manually
* Reads direction (F, B, L, R, X) and speed input

### 3. Wireless Communication (Bluetooth)

recvWithEndMarker();

parseData();

Function:
* Receives commands from external device (HC-05)
* parse direction and speed values
* Updates robot movement automatically

### 4. Motor Control Functions:

Right Motor

void rightMotor(int motorSpeed)

Left Motor

void leftMotor(int motorSpeed)

Function:
* Controls direction using HIGH/LOW signals
* Controls speed using PWM (analogWrite)
* Positive = forward, Negative = reverse, 0 = stop

### 5. Movement Logic:

if (botDirection == "F") { ... }

if (botDirection == "B") { ... }

Function:
* Assigns motor behavior based on the command
* Ensures correct wheel direction for movement

### 6. Collision Avoidance (Core Feature):

if (distance < 10.00)

{

  rightMotor(0);

  leftMotor(0);

}

Function:
* Stops robot when object is closer than 10 cm
* Prevents collision
* Implements real-time sensor feedback

### 7. Data Parsing Function:

void parseData()

Function:
* Splits incoming Bluetooth data
* Converts speed into an integer
* Stores direction and speed separately


# Results & Discussion

## Results 

##
## Discussion


# Conclusion

This laboratory exercise demonstrated how sensors and actuators can be integrated to create a basic robotic control system. An HC-SR04 ultrasonic sensor was used to measure distance and detect obstacles, while a motor driver allowed control of two motors through the Arduino RedBoard.

By combining these components, a collision-avoidance algorithm was successfully developed. The robot was able to measure distance, process sensor data, and automatically stop when an obstacle was detected within 10 cm.

This lab illustrated how sensing and mobility systems work together in robotics applications. These concepts are fundamental in modern autonomous systems such as self-driving vehicles, mobile robots, and industrial automation.

