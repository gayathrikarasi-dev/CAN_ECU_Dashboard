# Distributed Automotive Dashboard System using CAN on STM32F429ZIT6

## Project Overview
This project demonstrates a distributed automotive dashboard system using the CAN (Controller Area Network) protocol on the STM32F429ZIT6 microcontroller.

It simulates a real vehicle environment where multiple Electronic Control Units (ECUs) communicate over a CAN bus, and a central node collects and displays real-time vehicle data.

---

## System Architecture
The system consists of three CAN nodes connected through a CAN bus:

### Node 1 – Vehicle Data Transmitter
- Indicator status  
- Vehicle speed  
- Engine temperature  

### Node 2 – Engine & Time Transmitter
- Gear position  
- Engine RPM (via ADC input)  
- Real-Time Clock (RTC) in HH:MM:SS format  

### Node 3 – Dashboard Receiver
- Receives CAN messages from all nodes  
- Applies hardware CAN filtering  
- Displays formatted output via UART (Tera Term)  

---

## Hardware Components
- STM32F429ZIT6 Development Boards (x3)  
- CAN Transceivers (MCP2551 / TJA1050)  
- UART Terminal (Tera Term)  
- On-board LEDs for debugging  
- Potentiometer (for RPM simulation using ADC)  
- Push buttons / switches  
- DHT11 Sensor  

---

## Communication Details
- CAN Mode: Normal Mode  
- Identifier Type: Standard (11-bit)  
- Reception: Interrupt-driven  
- Filtering: Hardware CAN filter  
- Architecture: Multi-node distributed system  

---

## CAN Message IDs
| Parameter   | CAN ID |
|------------|--------|
| Indicator  | 0x101  |
| Speed      | 0x201  |
| Temperature| 0x301  |
| Gear       | 0x401  |
| RPM        | 0x501  |
| Time       | 0x601  |

---

## Sample UART Output
The dashboard node displays received CAN data in real time:

Time       Speed   RPM   Gear   Temp   Indicator  
12:45:33   45      67    G2     30°C   OFF  

---

## Key Features
- Interrupt-based CAN communication  
- Hardware filtering for efficient message handling  
- ADC-based RPM measurement  
- RTC integration for real-time display  
- UART output for monitoring via Tera Term  
- ISR-safe design using flags and `volatile` variables  
- Simulation of distributed automotive ECUs  

---

## Software Architecture
- Developed using STM32 HAL Drivers (STM32CubeMX)  
- CAN reception handled via interrupt callbacks  
- Main loop processes data using flag-based logic  
- Written in Embedded C  
- Safe communication between ISR and main loop  

---

## Learning Outcomes
- Understanding CAN bus communication  
- CAN filter configuration (mask mode)  
- Interrupt-driven embedded system design  
- Multi-node ECU communication  
- Real-time data processing  
- Automotive embedded system concepts  

---

## Future Improvements
- Integrate FreeRTOS for task-based architecture  
- Implement CAN error detection and handling  
- Add watchdog timer for reliability  
- Use LCD/OLED for graphical dashboard display  
- Implement diagnostic protocols (UDS simulation)  

---

## Demo
Data is displayed in real-time on Tera Term via UART interface.
