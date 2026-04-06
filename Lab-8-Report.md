Welcome to the BAE305-SP26-Lab8 wiki!
# Laboratory 8 - Take Control: The PID Feedback Controller
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/09/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak
* Patrick Faust

# Introduction
The purpose of this laboratory exercise was to develop a robotic control system capable of maintaining a specified distance from an object using feedback control. This was accomplished using an ultrasonic distance sensor as the measurement device and DC motors as actuators.

The system was enhanced by implementing a proportional-integral-derivative (PID) controller, which continuously adjusts motor output based on the difference between the desired distance (setpoint) and the measured distance. As described in the lab, the PID controller improves system responsiveness and stability by combining proportional, integral, and derivative effects .

During the lab, a remote-control robot system was modified to incorporate distance sensing and automatic stopping behavior. The final outcome was a robot capable of responding dynamically to its environment by stopping or adjusting movement based on proximity to an object.
# Methods/Tests

## Methods / Tests
### Equipment Used
* Arduino RedBoard
* HC-SR04 Ultrasonic Sensor
* TB6612FNG Motor Driver
* Two DC Motors
* Breadboard and jumper wires
* Arduino IDE

### System Overview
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

### Code Structure and Functionality

1. Sensor Measurement Section

duration = pulseIn(echoPin, HIGH);
distance = (duration * .0343) / 2;

Function:
* Sends ultrasonic signal and calculates distance
* Converts time into distance using speed of sound

2. Serial Input Control System

The HC-SR04 ultrasonic sensor was connected to the RedBoard to measure distance. The sensor works by sending ultrasonic pulses and measuring the time required for the signal to reflect off an object and return to the sensor. The travel time of the signal is used to calculate the distance between the sensor and the object.

> * Chart:

<img width="632" height="322" alt="Screenshot 2026-03-09 213811" src="https://github.com/user-attachments/assets/5d30d280-e456-4c21-9c31-c6fa694412ae" />

> * Diagram 1:

![IMG_8668](https://github.com/user-attachments/assets/9aa8071a-7c75-4728-966d-7b655619a02d)

### Motor Driver Setup

The TB6612FNG motor driver was used to control the speed and direction of the two motors. The motor driver acts as an H-Bridge, allowing the Arduino to control motors that require higher current than the microcontroller can supply directly.

> * Diagram 2:

![IMG_8669](https://github.com/user-attachments/assets/f7d52750-902a-4c9e-a7ae-50334c0991b8)

### Motor Speed Control

The motors were programmed to run at three different speeds using PWM signals.

> * Chart 2:

<img width="618" height="210" alt="Screenshot 2026-03-09 223340" src="https://github.com/user-attachments/assets/ac3cb9b2-74f8-4435-a5f9-9daa9aeff614" />

Commands were sent through the serial monitor to control motor movement.

The robot was tested for:
* forward movement
* turning left
* turning right
* backward movement

### Collision Avoidance Algorithm


# Results & Discussion

## Results 

##
## Discussion


# Conclusion

This laboratory exercise demonstrated how sensors and actuators can be integrated to create a basic robotic control system. An HC-SR04 ultrasonic sensor was used to measure distance and detect obstacles, while a motor driver allowed control of two motors through the Arduino RedBoard.

By combining these components, a collision-avoidance algorithm was successfully developed. The robot was able to measure distance, process sensor data, and automatically stop when an obstacle was detected within 10 cm.

This lab illustrated how sensing and mobility systems work together in robotics applications. These concepts are fundamental in modern autonomous systems such as self-driving vehicles, mobile robots, and industrial automation.

