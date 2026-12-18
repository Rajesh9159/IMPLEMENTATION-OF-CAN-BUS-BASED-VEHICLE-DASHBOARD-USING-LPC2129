# IMPLEMENTATION OF CAN BUS BASED VEHICLE DASHBOARD USING LPC2129

## Project Overview

This project demonstrates a CAN Bus based vehicle dashboard system using three ARM7 LPC2129 microcontrollers. The controllers communicate with each other through the CAN (Controller Area Network) protocol to perform different vehicle dashboard operations.

The system demonstrates indicator control, wiper movement, and dashboard status monitoring using Embedded C programming.

## Features

- Left and Right Indicator Control using shifting LED patterns.
- Wiper Movement Demonstration using a Servo Motor.
- Dashboard Status Display on a 20×4 LCD.
- CAN Bus Communication between three LPC2129 controllers.
- Switch-based operation control.

## System Architecture

The project consists of three LPC2129 microcontroller nodes.

| Controller | Role | Hardware |
|---|---|---|
| Controller 1 | Transmitter | Switches, 20×4 LCD |
| Controller 2 | Indicator Receiver | 8 Onboard Active-Low LEDs |
| Controller 3 | Wiper Receiver | Servo Motor |

## Working Principle

1. The transmitter controller reads the input from physical switches.
2. Based on the selected switch, the corresponding operation is displayed on the 20×4 LCD.
3. The transmitter sends the appropriate CAN message through the CAN bus.
4. The indicator receiver receives the message and controls the left or right indicator using shifting LED patterns.
5. The wiper receiver receives the corresponding message and controls the servo motor to demonstrate wiper movement.

## Components Used

- 3 × LPC2129 ARM7 Microcontroller Boards
- CAN Transceivers
- 20×4 Alphanumeric LCD
- Input Switches
- 8 Onboard Active-Low LEDs
- Servo Motor

## Software and Technologies

- **Programming Language:** Embedded C
- **Microcontroller:** ARM7 LPC2129
- **Communication Protocol:** CAN Bus
- **Development Platform:** Embedded System Development Environment

## Applications

- Automotive Dashboard Systems
- Vehicle Indicator Control
- Automatic Wiper Control
- CAN-Based Embedded Communication
- Automotive Embedded Systems

## Author

**RAJESH G**

**Institute:** Vector Institute, Chennai  
**Vector ID:** V26CE1R1  
**Course:** Embedded System

---

*This project was developed as part of the Embedded System course at Vector Institute, Chennai.*
