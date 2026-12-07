## Step 1: Initial Research and Planning

The project began by researching existing automatic temperature-controlled fans and Arduino-based temperature monitoring systems.

The research focused on temperature sensors, motor drivers, PWM motor control, LCD displays, and adjustable temperature control.

Based on this research, an Arduino UNO was selected as the main controller because it provides the analog and digital connections required to integrate the different electronic components.

## Step 2: LCD Display Installation

The LCD was connected to the Arduino using a four-bit parallel communication configuration.

Initially, the LCD did not display readable information because of a contrast adjustment problem. The contrast connection was investigated and corrected until the display successfully produced readable characters.

The LCD was then programmed to display the measured temperature, desired temperature, and fan operating percentage.

## Step 3: Temperature Sensor Installation

The DHT11 temperature sensor was connected to the Arduino to measure the surrounding temperature.

The necessary Arduino libraries were installed, and the sensor was tested independently before being integrated into the complete system.

An initial sensor communication error was encountered. The sensor connections and program were checked until valid temperature measurements were obtained.

## Step 4: Potentiometer Installation

A potentiometer was installed to allow the user to select the desired temperature.

The two outside terminals were connected to 5 V and ground, while the middle terminal was connected to analog pin A1.

The Arduino converts the analog reading, ranging from 0 to 1023, into a temperature setpoint using the map() function.

The temperature adjustment range was expanded from its original 20–40°C range to 10–40°C to allow the different fan operating states to be demonstrated at normal room temperature.

## Step 5: Motor Driver and Fan Installation

The DC motor was connected to an L293D motor driver. The motor driver allows the Arduino to control the motor without supplying the motor current directly through an Arduino output pin.

An external power supply was used for the motor, and a common ground was established between the Arduino and the motor power supply.

Initially, the motor operated at a constant speed because the motor driver's enable connection was connected to a constant voltage supply.

This issue was corrected by connecting the enable input to Arduino PWM pin D9. The Arduino was then able to control the motor using different PWM duty cycles.

## Step 6: Integration of the Main System

After testing the individual components, the temperature sensor, potentiometer, LCD, motor driver, and fan were integrated into a single Arduino program.

The program continuously compares the measured temperature with the user-selected temperature setpoint and determines the appropriate fan operating level.

The LCD provides feedback to the user by displaying the measured temperature, setpoint, and fan PWM percentage.

## Step 7: Installation of LED Temperature Indicators

Three LEDs were added to improve the functionality and usability of the system.

Green LED: Indicates that the measured temperature is below the desired temperature.

Yellow LED: Indicates that the measured temperature is slightly above the desired temperature.

Red LED: Indicates that the measured temperature is significantly above the desired temperature.

A second breadboard was added because the original breadboard had limited available space.

During the initial LED test, an electrical connection issue occurred because both terminals of certain components were placed in the same electrically connected breadboard group.

The wiring was corrected by placing component terminals in separate electrical groups. Each LED was then tested independently using a simple Arduino blinking program.

All three LEDs were successfully tested.

## Step 8: Installation of the Active Buzzer

An active buzzer was added to provide an audible warning when the temperature exceeds the desired temperature by a significant amount.

The buzzer was connected to Arduino pin A3, which was configured as a digital output.

The buzzer was independently tested using a program that turned it on and off at one-second intervals.

After successful testing, the buzzer was integrated into the main temperature-control program.

## Step 9: Final Programming and Integration

The final Arduino program combines the temperature sensor, potentiometer, LCD, motor driver, three LEDs, and active buzzer.

The program uses conditional statements to determine the operating state of the system based on the difference between the measured and desired temperatures.

The millis() function is used to control the intermittent buzzer and flashing red LED without introducing long blocking delays into the main program.

Sensor error handling was also included to disable the actuators when a valid temperature reading is unavailable.
