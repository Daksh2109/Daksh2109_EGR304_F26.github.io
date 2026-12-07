---
title: Welcome
tags:
- EGR 304
- Automatic Pet Food Dispenser
- Motor Control
---

<center>
<font size="6">Daksh Raghav Preetha Datasheet</font><br>
as part of<br>
<font size="8">Automatic Pet Food Dispenser</font><br>
for<br>
<font size="5">Team 101</font><br>

**Final Submission: December 6, 2026**
</center>

## Introduction

This individual datasheet documents the design, development, manufacturing, assembly, and testing of the motor-control subsystem for an Automatic Pet Food Dispenser created as part of EGR 304.

The purpose of this project is to develop a system capable of dispensing pet food automatically using electronic controls and a motor-driven mechanism.

My individual responsibility focuses on controlling the DC motor responsible for dispensing food, providing the required power to the control circuitry, and establishing an electrical interface with the team's other subsystem.

This datasheet documents the engineering design process, component selection, Bill of Materials (BOM), electrical schematic, power budget, PCB development, firmware development, hardware testing, and proposed improvements for a future hardware revision.

### Project Summary

* The Automatic Pet Food Dispenser is designed to provide a convenient and reliable way to dispense food for pets without requiring manual operation every time. The system combines electronic controls, a motor-driven dispensing mechanism, and coordinated communication between subsystems to release food when requested.

* The overall design uses a microcontroller-based control system to coordinate the dispensing process. When a dispensing request is generated, the motor-control subsystem is intended to receive a digital signal and activate the DC motor to operate the food-dispensing mechanism.

* The project aims to create a functional, affordable, and reliable prototype while maintaining a design that can be tested, assembled, and improved throughout the engineering development process.

* My subsystem contributes to the overall project by providing the electrical motor-control and power-regulation functions needed to operate the dispensing mechanism.

Additional information about the overall product and team development process is available in the [Team 101 Project Report](https://egr304-2026-f-101.github.io/).

---

## My Contribution

My responsibility for the Automatic Pet Food Dispenser project is the design and development of the **Motor-Control and Power-Regulation Subsystem**.

The original subsystem design uses a PIC18F57Q43 Curiosity Nano microcontroller to control a FIT0492-B 12V DC gearmotor through a DRV8874 H-bridge motor driver. The H-bridge is intended to allow the microcontroller to control motor operation electronically.

A 12V DC power supply provides power to the motor driver and motor, while an L7805CV linear voltage regulator converts the 12V supply to 5V for the microcontroller and supporting circuitry.

The subsystem also includes a manual pushbutton for local activation, an external red LED for debugging, and an 8-pin header interface for connecting to the team's other subsystem.

The communication interface is designed to allow the motor-control subsystem to receive a digital dispensing request and operate the motor for the required dispensing cycle.

### Individual Design Responsibilities

My individual design responsibilities throughout the semester included:

- Developing the individual subsystem block diagram.
- Selecting the motor, H-bridge driver, voltage regulator, and power supply.
- Designing the motor-control and power-regulation schematic using KiCad.
- Establishing the digital interface between the motor-control subsystem and the other subsystem.
- Creating the Bill of Materials and identifying component suppliers.
- Calculating the electrical power requirements and safety margins.
- Configuring the PIC18F57Q43 microcontroller using MPLAB Code Configurator.
- Developing embedded C firmware using MPLAB X IDE.
- Designing the printed circuit board using KiCad.
- Preparing Gerber files for PCB manufacturing.
- Manufacturing and assembling the individual PCB.
- Soldering and connecting electrical components.
- Conducting hardware testing and troubleshooting.
- Evaluating alternative solutions to hardware assembly issues.
- Identifying improvements for a future hardware revision.
- Documenting the engineering development process.

---

## Final Hardware Development

The original motor-control subsystem was developed from an initial block diagram into a complete electrical schematic and PCB layout. The PCB was manufactured and assembled, and firmware was developed for the intended automatic and manual dispensing functions.

During hardware assembly, a physical incompatibility was identified between the selected DRV8874 motor driver package and the footprint implemented on the manufactured PCB.

A FAN8100N motor driver was attempted as a temporary replacement using external jumper-wire connections. The supply voltage was reduced to 9V during replacement testing to accommodate the alternative motor driver.

Although the microcontroller was successfully programmed, successful motor operation was not established during hardware testing.

The limitations identified during assembly and testing provided valuable engineering experience and helped establish the proposed improvements documented in the Hardware V2.0 section.

---

## Individual Datasheet Sections

The following sections document the engineering decisions, calculations, design files, manufacturing process, and hardware development supporting my individual subsystem.

### 01 – Individual Block Diagram

The [Individual Block Diagram](01-Block-Diagram/Block-Diagram.md) section illustrates the functional architecture of the motor-control subsystem, including power distribution, microcontroller control, motor driving circuitry, manual activation, and communication with the team's other subsystem.

It also explains how the individual subsystem components contribute to the overall product requirements.

### 02 – Component Selection

The [Component Selection](02-Component-Selection/Component-Selection.md) section explains the selection of the motor, H-bridge motor driver, voltage regulator, and power supply based on their electrical specifications and suitability for the dispensing mechanism.

This section also documents the final major component selections, microcontroller pin assignments, MCC configuration, and the alternative motor driver attempted during hardware testing.

### 03 – Bill of Materials (BOM)

The [Bill of Materials](03-BOM/BOM.md) section lists the components selected for the original motor-control subsystem, including quantities, manufacturers, supplier information, and estimated costs.

### 04 – Schematic Design

The [Schematic Design](04-Schematic/schematic.md) section contains the KiCad electrical schematic for the subsystem, including the microcontroller, motor driver, power regulation, input interface, and supporting components.

This section also addresses the external design review feedback, hardware assembly limitations, and proposed schematic improvements.

### 05 – Power Budget

The [Power Budget](05-Power-Budget/Power-Budget.md) section calculates the estimated electrical current and power requirements of the original subsystem, evaluates the selected power supply, and includes safety margins for reliable operation.

A downloadable power budget spreadsheet is also provided to support the engineering calculations.

### 06 – PCB Design

The [PCB Design](06-PCB-Design/pcb.md) section documents the printed circuit board developed for the individual motor-control subsystem.

This section includes the front and back ECAD layouts, photographs of the unpopulated and assembled PCB, downloadable KiCad project files, and Gerber manufacturing files.

### 07 – Hardware V2.0

The [Hardware V2.0](07-Hardware-V2.0/index.md) section identifies the limitations encountered during the original hardware development process and proposes improvements for a future hardware revision.

These improvements include correcting the motor driver footprint, adding dedicated test points and additional header pins, improving electrical protection, verifying power regulation, and implementing a structured hardware testing procedure.

### 08 – Resources

The [Resources](08-Resources/index.md) section provides access to supporting engineering documentation, firmware project files, electrical design files, manufacturing files, and manufacturer resources used throughout the project.

---

## Project Conclusion

The development of the individual motor-control and power-regulation subsystem provided practical experience in electrical engineering design, embedded systems programming, PCB manufacturing, hardware assembly, and system integration.

Throughout the semester, the subsystem progressed from initial component selection and block diagram development to electrical schematic design, PCB manufacturing, firmware development, and hardware testing.

Although hardware assembly limitations prevented successful motor operation from being established, the development process identified important improvements related to component footprint verification, motor driver compatibility, electrical testing accessibility, and hardware and firmware integration.

These findings have been documented throughout this datasheet and incorporated into the proposed Hardware V2.0 improvements.

The completed individual datasheet provides a comprehensive record of the engineering development process and establishes a foundation for future improvements to the Automatic Pet Food Dispenser.

---

## Project Information

| Category | Details |
|---|---|
| Student | Daksh Raghav Preetha |
| Course | EGR 304 |
| Semester | Fall 2026 |
| Team | Team 101 |
| Project | Automatic Pet Food Dispenser |
| Individual Subsystem | Motor Control and Power Regulation |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Electrical Design Software | KiCad |
| Firmware Development Software | MPLAB X IDE |
| Final Submission | December 6, 2026 |

---

<center>

**Arizona State University**

EGR 304 – Fall 2026

Copyright © 2026 Daksh Raghav Preetha | Team 101

</center>
