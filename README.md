[Watch This Video For a Demo!](https://drive.google.com/file/d/1475CVV-e_jdA7s1ZNlz5wYbfmYQaA9Us/view?usp=sharing)



# Arduino Ultrasonic Radar Scanner


## Project Overview


The Arduino Ultrasonic Radar Scanner is an introductory robotics and electronics project that uses an ultrasonic distance sensor and a servo motor to detect objects across a scanning range.


An HC-SR04 ultrasonic sensor is mounted onto an SG90 servo motor, allowing it to rotate horizontally while continuously measuring the distance to nearby objects. The Arduino Uno R3 processes the sensor readings and transmits angle and distance measurements to a computer through serial communication.


The collected data can then be used in a Processing application to create a visual radar-style display.


## Components & Materials


| Component | Purpose |
|---|---|
| Elegoo Uno R3 | Main microcontroller |
| HC-SR04 Ultrasonic Sensor | Measures distance to nearby objects |
| SG90 Servo Motor | Rotates the ultrasonic sensor |
| Breadboard | Distributes power and simplifies wiring |
| Jumper Wires | Connects electronic components |
| USB Cable | Powers the Arduino and enables serial communication |


## Hardware Connections


### Ultrasonic Sensor (HC-SR04)


| Sensor Pin | Arduino Connection |
|---|---|
| VCC | 5V |
| TRIG | Digital Pin 10 |
| ECHO | Digital Pin 11 |
| GND | GND |


### Servo Motor (SG90)


| Servo Wire | Arduino Connection |
|---|---|
| Brown/Black | GND |
| Red | 5V |
| Orange/Yellow | Digital Pin 12 |


## How It Works


1. **Servo Rotation:** The Arduino commands the servo motor to rotate between 15° and 165°, then back to 15°.
2. **Ultrasonic Detection:** At each angular position, the HC-SR04 emits an ultrasonic pulse and measures the time it takes for the reflected sound wave to return.
3. **Distance Calculation:** The Arduino calculates the distance using the measured pulse duration and the speed of sound.
4. **Serial Communication:** The Arduino transmits the current servo angle and measured distance to the computer.
5. **Radar Visualization:** The transmitted measurements can be interpreted by a Processing application to display detected objects in a radar-style interface.


## Software & Libraries


- Arduino IDE
- Arduino Servo Library
- Processing IDE (for optional radar visualization)
- Serial communication at 9600 baud


## Data Transmission


The Arduino sends measurements in the following format:


`angle,distance.`


Example:


`45,32.`


Where:
- `45` represents the servo's current angle in degrees.
- `32` represents the measured distance in centimeters.


This format allows the Processing application to identify each measurement and associate it with the corresponding scanning angle.


## Project Objectives


This project explores several foundational engineering and programming concepts:


- Microcontroller programming using Arduino.
- Ultrasonic distance measurement.
- Servo motor control and angular positioning.
- Digital input and output.
- Serial communication between hardware and software.
- Real-time sensor data collection and visualization.
- Integration of mechanical and electronic components.


## Potential Improvements


Future iterations could incorporate:


- A 3D-printed mounting structure for the servo and ultrasonic sensor.
- Improved sensor filtering to reduce measurement noise.
- Adjustable scanning angles and rotation speeds.
- Multiple ultrasonic sensors for expanded detection.
- A more advanced radar visualization with object tracking.
- Improved power management for more reliable operation.


## Skills Developed


**Mechanical Engineering:** Servo positioning, mounting mechanisms, and mechanical integration.


**Electrical Engineering:** Circuit construction, power distribution, sensor connections, and electronic components.


**Programming:** Arduino C/C++, conditional logic, loops, functions, and hardware control.


**Computer Engineering:** Serial communication, sensor data processing, and software-based visualization.


## Project Summary


The Arduino Ultrasonic Radar Scanner demonstrates how mechanical movement, electronic sensing, and software can work together to create a functional object-detection system. It provides a foundation for more advanced robotics, automation, sensing, and embedded systems projects.





