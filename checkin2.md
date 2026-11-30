# Check-in 2 – System Integration and Testing

**Date:** November 30, 2026  
**Project:** Automatic Temperature-Controlled Fan

## 1. Project Progress

Since Check-in 1, I have completed the hardware assembly and programming of my automatic temperature-controlled fan. I successfully connected and tested the following components:

- Arduino Uno R3
- DHT11 temperature sensor
- 16×2 LCD display
- Potentiometer
- L293D motor driver
- DC motor and fan
- External motor power supply


![Image description](Screenshot 2026-11-30 085018.png)

Each component was tested individually before being integrated into one complete system. The DHT11 measures the surrounding temperature, while the potentiometer allows the user to adjust the desired temperature. The LCD displays the measured temperature, desired temperature, and fan operating status.

The Arduino compares the measured temperature with the desired temperature and automatically adjusts the fan using pulse-width modulation (PWM).

## 2. Scheduled Goal

I successfully met my main scheduled goal of assembling, programming, and testing the automatic temperature-controlled fan.

The system can now:

- Measure the surrounding temperature.
- Display temperature readings on the LCD.
- Adjust the desired temperature using a potentiometer.
- Automatically turn the fan on and off.
- Adjust the motor power using PWM.
- Display the commanded fan duty cycle on the LCD.

The main functionality of the project is operational.


## 4. Changes to the Original Plan

No major changes to the original project objective are necessary. However, I made minor changes to the circuit design and wiring to improve functionality.

These changes included:

- Removing the unnecessary LCD contrast potentiometer.
- Connecting the LCD contrast pin directly to ground.
- Connecting the motor driver's enable pin to Arduino PWM pin 9.
- Implementing a safety condition that turns off the motor if the temperature sensor fails.

These modifications allowed me to achieve the original project objective without replacing any major components.

## 5. Final Project Plan

The remaining work will focus on validating the system's performance and completing the project documentation.


