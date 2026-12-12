# Automatic Temperature-Controlled Fan

**ECGR 2161 – Mechatronics I**  
UNC Charlotte | Fall 2026

## Project Overview

The original goal of this project was to design and build an automatic temperature-controlled fan using an Arduino UNO. The system uses a DHT11 sensor to measure the room temperature and a potentiometer to allow the user to select a desired temperature. The Arduino automatically adjusts the fan speed using PWM, while an LCD displays the current temperature, desired temperature, and fan operating percentage. For extra credit, I expanded the original design by incorporating three LED indicators (green, yellow, and red) and an active buzzer. The LEDs provide visual indications of different operating conditions, while the buzzer provides an audible warning when the temperature difference becomes significant. These additional features improve the functionality of the system and demonstrate the integration of multiple actuators and a more advanced control algorithm.

<img src="V.png" width="400">

## Equipment

- Arduino Uno R3
- DHT11 temperature and humidity sensor
- L293D motor driver
- DC motor with fan blade
- 16×2 LCD display
- Two 10 kΩ potentiometers
- Breadboard
- Jumper wires
- External power supply
- 3 LEDs

## Check-in 
- ### Check-in 1

   [Check-in 1 – Initial Assembly and Research](checkin1.md)

- ### Check-in 2 – System Integration and Testing
   [Check-in 2 – System Integration and Testing](checkin2.md)

## Project Discription 
[Discription](Project-Discription.md)

## Project Documentation
[Documentation](Documentation.md)

## System diagram
[System diagram](System_Diagram.md)

## Circuit Diagram 
[CIrcuit Diagram](CIRCUIT_DIAGRAM.md)

## CODE 
[ARDUINO CODE](CODE.md)



https://github.com/user-attachments/assets/3fc57e7d-e367-414b-a885-df0fe7236966



##  Reflection and Discussion
Throughout this project, I gained a better understanding of how sensors, actuators, electronic components, and programming work together to create a mechatronic system. I successfully achieved my original goal of building an automatic temperature-controlled fan that adjusts its operating speed based on the difference between the current room temperature and the desired temperature. I also exceeded my original goals by incorporating three LED indicators and a buzzer to provide visual and audible warnings.
My project could be improved by incorporating a more accurate temperature and humidity sensor, such as the DHT22, and implementing smoother fan speed control. With a larger budget and more time, I would replace the current DC motor with a quieter and more energy-efficient brushless DC fan. To turn this project into a usable commercial product, I would design a protective enclosure, replace the breadboard connections with a printed circuit board, and add a reliable power supply. The system is similar to commercially available temperature-controlled fans and automatic cooling systems. Other possible improvements include wireless control through a smartphone, remote temperature monitoring, and an automatic shutdown feature. These improvements would make the system more reliable, efficient, and convenient for everyday use.
