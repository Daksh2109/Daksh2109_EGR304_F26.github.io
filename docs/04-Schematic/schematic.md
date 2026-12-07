---
title: Schematic
---

# Schematic Design

## Overview

The individual schematic was designed to support the motor-control subsystem of the Automatic Pet Food Dispenser. The primary function of this subsystem is to control the DC gearmotor responsible for operating the food dispensing mechanism based on automatic dispensing requests from the team's control subsystem or manual activation through a pushbutton.

The original schematic utilizes a 12V DC power supply to provide power to the motor driver and the DC gearmotor. An L7805CV linear voltage regulator converts the input voltage into a regulated 5V supply for the PIC18F57Q43 Curiosity Nano microcontroller and supporting control circuitry.

The microcontroller monitors the automatic dispensing request and manual pushbutton inputs and generates digital control signals for the DRV8874 H-bridge motor driver. An external red LED is included to provide visual feedback during motor activation. Supporting resistors, capacitors, and an input protection fuse are incorporated to support electrical stability, signal conditioning, and circuit protection.

## Individual Schematic

<img width="1220" height="815" alt="Individual Motor Control Subsystem Schematic" src="https://github.com/user-attachments/assets/f7d86a2d-b403-4f97-a56c-02d01f8422c7" />

**Figure 01:** Individual motor-control subsystem schematic used for the original PCB design and manufacturing.

## Final Hardware Changes

During PCB assembly, a physical incompatibility was identified between the selected DRV8874 motor driver package and the footprint implemented on the manufactured PCB. Although the DRV8874 was electrically suitable for the intended application, its physical dimensions prevented direct installation onto the PCB.

To address this issue, a FAN8100N motor driver was attempted as a temporary replacement using external jumper-wire connections. The input supply voltage was reduced from 12V to 9V during replacement testing to accommodate the replacement motor driver's lower voltage rating. The replacement also introduced differences in pin configuration, control signals, and current capability. Successful motor operation was not established during hardware testing.

The schematic shown above represents the original manufactured PCB design. The temporary motor driver replacement was not incorporated into a revised PCB layout.

## External Design Review Feedback

During the external design review, several recommendations were provided to improve the schematic and overall hardware design. These included identifying the color of the external LED, providing additional header pins, and incorporating dedicated test points for ground and motor control signals.

The external debug LED used in the subsystem is red and is connected to the RD1 microcontroller output through a 330-ohm current-limiting resistor. Clearly identifying the LED color in the schematic would improve component identification and documentation.

Additional header pins for the regulated 5V supply, ground, unused GPIO pins, and important control signals would improve accessibility during hardware testing and provide flexibility for future expansion.

Dedicated test points would also improve the ability to troubleshoot the subsystem. Recommended test point locations include GND, the 12V input supply, the regulated 5V supply, MOTOR_IN1, Motor_Sleep, MOTOR_OUT1, MOTOR_OUT2, DISPENSE_REQ, MANUAL_BTN, and DEBUG_LED. These test points would allow individual electrical signals to be measured using a digital multimeter or oscilloscope without directly probing component pins.

Since the original PCB had already been manufactured, the additional test points and header pins were not physically implemented. These recommendations have instead been incorporated into the proposed Hardware V2.0 improvements.

## Proposed Schematic Improvements

A future revision of the schematic would incorporate the following improvements:

- Correct the motor driver footprint to match the selected physical component.
- Clearly identify the external LED as red.
- Identify the selected voltage regulator as the L7805CV.
- Add dedicated ground, power, and motor control test points.
- Add additional power, ground, and GPIO header pins.
- Verify motor driver voltage and current compatibility.
- Improve motor current protection and thermal management.
- Improve accessibility for electrical measurements and troubleshooting.
- Verify all microcontroller pin assignments and motor driver control signals.

These improvements would increase the reliability, manufacturability, accessibility, and maintainability of the motor-control subsystem.

Additional details regarding the proposed improvements are available on the [Hardware V2.0](../07-Hardware-V2.0/index.md) page.

## Resources

The following files provide access to the original schematic and complete electrical design project.

- [Download High-Resolution Schematic (PDF)](EGR%20304%20Pet%20Food%20Dispenser%20Individual%20subsystem%20%281%29.pdf)
- [Download Complete KiCad ECAD Project (ZIP)](EGR%20304%20Pet%20Food%20Dispenser%20Individual%20subsystem.zip)

## Conclusion

The original schematic established the electrical foundation for the individual motor-control subsystem by integrating power regulation, microcontroller control, motor driving circuitry, manual activation, and communication with the team's other subsystems.

The hardware assembly process and external design review identified several opportunities for improvement. These findings have been documented and incorporated into the proposed Hardware V2.0 design to support a more reliable future hardware revision.
