# EV-Battery-Management-System-BMS
Design and simulation of an embedded Battery Management System for Electric Vehicles using ESP32, MATLAB/Simulink and sensor-based protection mechanisms

Project Overview

This project focuses on designing an embedded Battery Management System (BMS) for Electric Vehicles using ESP32 and MATLAB/Simulink.

The system monitors battery voltage, current and temperature to ensure safe battery operation and protection.

Objectives

- Monitor battery voltage and current.
- Detect overvoltage and undervoltage conditions.
- Detect overcurrent conditions.
- Monitor battery temperature.
- Protect the battery from deep discharge.
- Disconnect the battery during fault conditions using MOSFET switching.

Components Used

- ESP32 Microcontroller
- Lithium-ion Battery (18650)
- Voltage Sensor
- ACS712 Current Sensor
- LM35 Temperature Sensor
- MOSFET
- IR2104 Gate Driver
- LM2596 Buck Converter
- OLED/LCD Display

Software Used

- MATLAB
- MATLAB/Simulink
- Arduino IDE

Working Principle

The voltage, current and temperature sensors continuously monitor the battery parameters. The ESP32 processes the sensor values and compares them with predefined safety limits.

When an abnormal condition such as overvoltage, undervoltage, overcurrent or overheating occurs, the protection system switches OFF the MOSFET to disconnect the battery and prevent damage.

Applications

- Electric Vehicles
- Electric Scooters
- E-Bikes
- Battery Protection Systems

Project Outcome

The proposed system provides battery monitoring and protection against abnormal operating conditions, improving the safety and reliability of EV battery systems.

Future Scope

- State of Charge (SOC) estimation.
- Wireless battery monitoring.
- IoT-based battery management.
- Real-time hardware implementation.
