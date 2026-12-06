---
title: Individal Block Diagram
---

## Overview

The motor control subsystem is responsible for controlling the dispensing mechanism of the automatic pet food dispenser. The subsystem uses a PIC18F57Q43 Curiosity Nano microcontroller to receive a dispensing request from the team's control subsystem or a manual pushbutton. The microcontroller processes these digital inputs and generates control signals intended to operate the DC gearmotor through an H-bridge motor driver.

The subsystem also incorporates a regulated 5V power supply, an external red debug LED, and a communication connector for integration with the other team subsystems.

## Block Diagram Elements and Product Requirements

### DC Power Supply

The PSAW65I-12-B1 power supply was originally selected to provide 12V DC at up to 5A. It was selected to provide sufficient power for the motor and control electronics. A 9V supply was used during testing of the replacement motor driver.

### Voltage Regulator – L7805CV

The L7805CV voltage regulator converts the external DC supply into a regulated 5V supply for the microcontroller and associated control circuitry. This provides the required operating voltage for the digital electronics and supports reliable subsystem operation.

### Microcontroller – PIC18F57Q43 Curiosity Nano

The microcontroller serves as the primary control unit of the motor control subsystem. It receives dispensing requests, processes manual button inputs, and generates motor control and status indication signals. This supports the team's requirement for automatic and manual food dispensing.

### H-Bridge Motor Driver

The H-bridge provides an interface between the low-current microcontroller outputs and the higher-current DC motor. The DRV8874 was originally selected, but a FAN8100N was attempted as a replacement due to physical footprint compatibility issues encountered during PCB assembly. Successful motor operation with the replacement driver was not established during testing.

### DC Gearmotor – FIT0492-B

The FIT0492-B is a 12V, 100 RPM DC gearmotor selected to drive the food dispensing mechanism. Its geared construction provides reduced rotational speed and increased torque, supporting controlled movement of the dispensing mechanism.

### Manual Pushbutton

The manual pushbutton provides an alternative method of activating the dispensing mechanism independently of the automatic dispensing request. This supports manual operation and subsystem testing.

### External Red Debug LED

The external red LED is intended to provide visual feedback when a dispensing operation is activated. This allows users and developers to identify the intended operating status of the subsystem and assists with troubleshooting.

### Team Communication Connector

The communication connector provides a digital interface between the motor control subsystem and the other team subsystems. It allows the microcontroller to receive the DISPENSE_REQ signal, supporting coordinated automatic food dispensing.

## External Design Review Improvements

Following the external design review, the individual block diagram was updated to reflect the latest microcontroller pin assignments, motor driver selection, and hardware configuration. The two motor output arrows were consolidated into a single arrow representing both physical motor connections, addressing the feedback received from the teaching team.
##  Block Diagram 

<img width="628" height="600" alt="Screenshot 2026-12-06 134614" src="https://github.com/user-attachments/assets/5b7270b5-ed89-421c-8351-6803cd54cc19" />


