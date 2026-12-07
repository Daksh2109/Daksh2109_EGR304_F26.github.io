---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

The first version of the motor-control subsystem for Team 101's Automatic Pet Food Dispenser was designed using KiCad, manufactured as a printed circuit board, assembled, and subjected to hardware testing.

The subsystem was designed to receive automatic dispensing requests from the team's control subsystem and manual dispensing requests from a pushbutton. The PIC18F57Q43 Curiosity Nano processes these inputs and generates control signals intended to operate the DC gearmotor through an H-bridge motor driver.

Although the original design addressed the primary electrical requirements of the subsystem, several limitations were identified during PCB assembly and hardware testing.

The purpose of Hardware V2.0 is to identify these limitations and propose improvements that would increase the reliability, functionality, manufacturability, and ease of troubleshooting of a future hardware revision.

---

## Original Hardware Design

The original motor-control subsystem consisted of the following major components:

- PIC18F57Q43 Curiosity Nano microcontroller
- DFRobot FIT0492-B 12V DC gearmotor
- Texas Instruments DRV8874 H-bridge motor driver
- STMicroelectronics L7805CV linear voltage regulator
- 12V DC external power supply
- Manual activation pushbutton
- External red debug LED
- Communication connector
- Supporting resistors and capacitors
- Input protection fuse

The original PCB was designed to integrate the power regulation, motor control, microcontroller, and communication circuitry into a single hardware assembly.

### Original Schematic

<img width="1443" height="847" alt="Screenshot 2026-10-29 195758" src="https://github.com/user-attachments/assets/64eb6f42-87d5-43c8-9bfe-c6992b2597a5" />

The original schematic provides the basis for identifying the proposed improvements for Hardware V2.0.

---

## 1. Motor Driver Footprint Improvement

### Problem Identified

The most significant issue encountered during hardware assembly was the physical incompatibility between the DRV8874 motor driver and the footprint implemented on the manufactured PCB.

The purchased DRV8874 uses a small surface-mount package that could not be directly installed into the mounting arrangement provided on the PCB.

Although the component was electrically suitable for the intended motor-control application, the physical footprint prevented successful installation.

### Temporary Solution

To address this issue, the FAN8100N motor driver was attempted as a temporary replacement using external jumper-wire connections.

The replacement motor driver introduced several limitations:

- Lower operating supply voltage.
- Lower peak motor current capability.
- Different pinout and control interface.
- Additional external wiring.
- Increased difficulty during troubleshooting.
- Reduced compatibility with the selected 12V motor.

The main supply voltage was reduced to 9V during replacement testing.

Successful motor operation was not established using this configuration.

### Proposed V2.0 Improvement

For Hardware V2.0, the PCB would be redesigned using the correct manufacturer-recommended DRV8874 footprint.

The following steps would be completed before manufacturing:

- Verify the exact manufacturer part number.
- Review the component package dimensions.
- Verify the pin spacing and numbering.
- Use the correct surface-mount footprint.
- Include the recommended exposed thermal pad.
- Compare the physical component with a 1:1 PCB layout printout.
- Verify the component placement using the KiCad 3D viewer.
- Confirm that the component can be assembled using the available soldering equipment.

If surface-mount assembly remains impractical, an appropriately rated motor driver module or alternative motor driver package could be considered.

### Expected Benefit

Correcting the motor driver footprint would eliminate the need for temporary jumper-wire connections and allow the subsystem to use a motor driver compatible with the intended 12V motor supply.

This would improve electrical reliability, mechanical stability, assembly quality, and overall system integration.

---

## 2. Motor Driver and Power Supply Compatibility

### Problem Identified

The original motor-control subsystem was designed around a 12V DC gearmotor and a DRV8874 motor driver.

The attempted FAN8100N replacement required a reduced 9V supply because of its lower motor supply voltage limit.

Operating the selected motor below its rated voltage can affect its speed, available torque, startup behavior, and dispensing performance.

The replacement driver also has a lower peak current capability than the originally selected DRV8874.

### Proposed V2.0 Improvement

Hardware V2.0 would return to the original 12V power supply configuration using a correctly installed DRV8874 or another motor driver with suitable voltage, current, and thermal ratings.

The motor driver would be evaluated against the following requirements:

- Compatibility with the 12V motor supply.
- Sufficient continuous motor current capability.
- Ability to accommodate motor startup current.
- Appropriate current regulation or protection.
- Compatibility with the microcontroller's digital outputs.
- Adequate thermal performance.
- Practical PCB assembly requirements.

### Expected Benefit

Improving motor driver and power supply compatibility would allow the motor to operate at its intended supply voltage and improve the likelihood of reliable dispensing performance.

---

## 3. Additional Electrical Test Points

### Problem Identified

The original PCB did not include dedicated test points for all important power and control signals.

During troubleshooting, electrical measurements had to be taken directly from component pins, headers, and other accessible connections.

This made it more difficult to isolate hardware problems and verify individual circuit functions.

The external design review also recommended adding test points for ground and motor control signals.

### Proposed V2.0 Improvement

Dedicated and clearly labeled test points would be added to the schematic and PCB layout.

| Test Point | Signal | Purpose |
|---|---|---|
| TP1 | GND | Provides a common measurement reference |
| TP2 | VIN | Verifies the main DC input voltage |
| TP3 | +5V | Verifies the regulated control voltage |
| TP4 | DISPENSE_REQ | Verifies the automatic dispensing request |
| TP5 | MANUAL_BTN | Verifies manual pushbutton operation |
| TP6 | MOTOR_IN1 | Verifies the motor control output |
| TP7 | Motor_Sleep | Verifies the original DRV8874 sleep control signal |
| TP8 | DEBUG_LED | Verifies the external LED control signal |
| TP9 | MOTOR_OUT1 | Verifies the motor driver output |
| TP10 | MOTOR_OUT2 | Verifies the motor driver output |
| TP11 | Motor_VREF | Verifies the motor current regulation reference voltage |

The test points would be positioned in accessible locations to allow measurements using a digital multimeter or oscilloscope.

### Expected Benefit

Dedicated test points would make it easier to identify whether a hardware problem originates from the power supply, voltage regulator, microcontroller, communication interface, or motor driver.

This would reduce troubleshooting time and improve the ability to validate individual subsystem functions.

---

## 4. Additional Header Pins

### Problem Identified

The original PCB provided a limited number of accessible connections for external testing and future expansion.

Additional header pins were also recommended during the external design review.

### Proposed V2.0 Improvement

Hardware V2.0 would include additional header connections for power, ground, unused GPIO pins, and important control signals.

| Header Connection | Purpose |
|---|---|
| +5V | Provides access to the regulated control supply |
| VIN | Provides access to the main DC supply |
| GND | Provides additional common ground connections |
| Spare GPIO | Supports future subsystem expansion |
| MOTOR_IN1 | Provides access to the motor control signal |
| Motor_Sleep | Provides access to the motor driver sleep signal |
| DISPENSE_REQ | Supports external communication testing |

The header pins would be clearly labeled on the PCB silkscreen.

### Expected Benefit

Additional header pins would improve hardware accessibility, simplify external testing, and provide flexibility for future modifications without requiring a complete PCB redesign.

---

## 5. External Debug LED Improvement

### Problem Identified

The original subsystem includes an external red debug LED intended to provide a visual indication of motor activation.

During hardware troubleshooting, successful activation of the external LED was not established.

The external design review also identified that the LED color was not specified in the original schematic.

### Proposed V2.0 Improvement

The external red debug LED circuit would be reviewed and verified before manufacturing the second PCB.

The following improvements would be implemented:

- Clearly identify the LED color as red in the schematic.
- Verify the LED anode and cathode connections.
- Verify the LED footprint orientation.
- Verify the 330-ohm current-limiting resistor.
- Verify the RD1 microcontroller output configuration.
- Add a test point to the LED control signal.
- Independently test the LED circuit before testing the motor driver.

The PCB silkscreen would also clearly indicate the LED polarity.

### Expected Benefit

A functional external debug LED would provide immediate visual feedback during dispensing and hardware troubleshooting.

It would also help determine whether the microcontroller is processing dispensing requests independently of the motor driver.

---

## 6. Power Regulation and Thermal Management

### Problem Identified

The original subsystem uses an L7805CV linear voltage regulator to convert the main DC supply voltage into a regulated 5V output.

Although the estimated control circuitry current is relatively low, the regulator dissipates electrical energy as heat because of the difference between its input and output voltages.

The original power budget estimates approximately 0.518W of regulator heat dissipation during normal operation from a 12V supply.

### Proposed V2.0 Improvement

The following improvements would be considered for the second hardware revision:

- Verify the regulated 5V output before connecting the microcontroller.
- Measure the actual control circuitry current.
- Measure the regulator temperature during extended operation.
- Provide sufficient clearance around the regulator.
- Improve copper area where appropriate for thermal management.
- Verify the input and output filtering capacitors.
- Evaluate a switching voltage regulator if improved efficiency is required.

A switching regulator could reduce power loss and heat generation compared with a linear regulator, although it would introduce additional circuit design considerations.

### Expected Benefit

Improved power regulation and thermal management would support reliable microcontroller operation and reduce the risk of excessive component temperatures.

---

## 7. Motor Current Protection

### Problem Identified

The selected FIT0492-B DC gearmotor can draw substantially more current during startup or stall conditions than during normal rated-load operation.

The original power budget estimates the following motor currents:

| Operating Condition | Estimated Current |
|---|---:|
| No Load | 170mA |
| Rated Load | 680mA |
| Unregulated Stall | 2190mA |

A food dispensing mechanism may experience increased mechanical resistance if food becomes jammed.

Without appropriate motor current protection, excessive current could damage the motor driver, motor, PCB traces, or other electrical components.

### Proposed V2.0 Improvement

Hardware V2.0 would include verification of the motor current regulation and protection circuitry.

The following improvements would be considered:

- Verify the DRV8874 current regulation configuration.
- Verify the VREF voltage divider.
- Verify the IPROPI resistor value.
- Measure motor startup and rated-load current.
- Verify PCB trace and connector current ratings.
- Validate the input fuse rating.
- Implement a maximum motor activation duration.
- Consider adding motor current monitoring for jam detection.

If motor current monitoring is implemented, the microcontroller could be programmed to stop the motor when an excessive current condition is detected.

### Expected Benefit

Improved motor current protection would reduce the risk of electrical damage and improve the reliability of the food dispensing mechanism during abnormal mechanical loading.

---

## 8. Firmware and Hardware Integration

### Problem Identified

The motor-control firmware was designed to monitor the automatic dispensing request and manual pushbutton inputs and generate the appropriate motor control outputs.

However, successful motor operation was not established during final hardware testing.

The motor driver replacement also introduced a different control interface from the original DRV8874 design.

### Proposed V2.0 Improvement

The firmware would be reviewed alongside the updated motor driver schematic to ensure that the digital control signals match the selected motor driver's operating requirements.

The following improvements would be implemented:

- Verify all GPIO assignments against the schematic.
- Verify the automatic dispensing request input.
- Verify manual pushbutton operation.
- Implement reliable pushbutton debouncing.
- Verify the external debug LED output.
- Verify the motor driver enable and sleep behavior.
- Initialize the motor outputs to a safe inactive state.
- Prevent unintended motor activation during startup.
- Verify the programmed dispensing duration.
- Consider implementing motor fault detection.

Each firmware function would be tested independently before integrating the complete dispensing operation.

### Expected Benefit

Improved firmware and hardware integration would reduce control errors and make it easier to identify whether a problem originates from the firmware or electrical circuitry.

---

## 9. PCB Manufacturing and Assembly Improvements

### Problem Identified

The original PCB manufacturing process produced the physical board, but the motor driver footprint issue demonstrated that electrical design verification alone is not sufficient.

A PCB can pass electrical and design rule checks while still containing a footprint that does not match the purchased component.

### Proposed V2.0 Improvement

Before manufacturing Hardware V2.0, the following verification process would be completed:

1. Verify the schematic connections.
2. Perform an Electrical Rules Check.
3. Verify all manufacturer part numbers.
4. Verify every component footprint.
5. Compare component dimensions with manufacturer datasheets.
6. Print the PCB layout at a 1:1 scale.
7. Check the physical fit of major components.
8. Verify PCB trace widths and clearances.
9. Perform a Design Rules Check.
10. Inspect the PCB using the KiCad 3D viewer.
11. Verify the Gerber manufacturing files.
12. Complete a final design review before ordering the PCB.

Additional attention would be given to connector orientation, component polarity, silkscreen labeling, and accessibility during soldering.

### Expected Benefit

A more comprehensive verification process would reduce manufacturing errors, avoid unnecessary component replacement, and improve the likelihood of successful assembly.

---

## 10. Improved Hardware Testing Procedure

Hardware V2.0 would be tested using a structured sequence rather than immediately testing the complete subsystem.

| Test Stage | Test Description | Expected Result |
|---|---|---|
| 1 | Visual inspection | Components correctly installed and oriented |
| 2 | Continuity testing | Intended connections verified |
| 3 | Short-circuit testing | No unintended shorts between power and ground |
| 4 | Input voltage testing | Correct main supply voltage |
| 5 | Regulator testing | Stable 5V output |
| 6 | Microcontroller programming | Firmware successfully programmed |
| 7 | External LED testing | LED responds to RD1 output |
| 8 | Pushbutton testing | Correct digital input response |
| 9 | Communication testing | Automatic dispensing request detected |
| 10 | Motor control signal testing | Correct digital output behavior |
| 11 | Motor driver testing | Correct output response |
| 12 | Motor operation testing | Motor rotates as intended |
| 13 | Integrated dispensing testing | Automatic and manual dispensing operate correctly |
| 14 | Current and temperature testing | Electrical and thermal limits verified |

Testing would begin with individual circuit functions and progress toward complete system integration.

This approach would help isolate faults and prevent multiple hardware issues from being investigated simultaneously.

---

## Hardware V1.0 and V2.0 Comparison

| Design Feature | Hardware V1.0 | Proposed Hardware V2.0 |
|---|---|---|
| Motor Driver Footprint | Incompatible mounting arrangement | Verified manufacturer-recommended footprint |
| Motor Driver | DRV8874 originally selected; FAN8100N attempted as replacement | Correctly installed DRV8874 or suitable alternative |
| Motor Supply | 12V intended; 9V used during replacement testing | Compatible 12V motor supply |
| Motor Connections | Temporary jumper-wire connections during replacement testing | Integrated and secure PCB connections |
| Test Points | Limited measurement accessibility | Dedicated power and control signal test points |
| Header Pins | Limited additional connections | Expanded power, ground, and GPIO headers |
| Debug LED | External LED activation not established | Independently verified external red LED |
| Voltage Regulation | L7805CV linear regulator | Verified thermal performance or switching regulator alternative |
| Motor Protection | Original current regulation design | Verified current regulation and potential jam detection |
| Firmware | Intended timed dispensing control | Verified motor control and improved fault handling |
| Manufacturing Verification | Original design verification | Additional physical footprint verification |
| Testing | Hardware troubleshooting | Structured subsystem testing procedure |
| Expandability | Limited | Improved accessibility and expansion capability |

---

## Contribution to Product Requirements

The proposed Hardware V2.0 improvements support the overall Automatic Pet Food Dispenser product requirements by addressing the electrical and manufacturing limitations identified during the first hardware revision.

The proposed improvements are intended to support:

- Reliable automatic food dispensing.
- Reliable manual food dispensing.
- Appropriate motor speed and torque.
- Stable electrical power delivery.
- Improved electrical protection.
- Easier hardware troubleshooting.
- Improved manufacturing and assembly.
- Reduced risk of hardware failure.
- Improved integration with the team's other subsystems.
- Future hardware and firmware expansion.

These improvements would help develop a more reliable and maintainable motor-control subsystem.

---

## Conclusion

The first hardware revision provided valuable experience in electrical component selection, schematic design, PCB layout, manufacturing, soldering, firmware development, and hardware troubleshooting.

The most significant limitation encountered was the incompatibility between the selected DRV8874 motor driver package and the footprint implemented on the manufactured PCB.

The attempted FAN8100N replacement introduced additional voltage, current, wiring, and integration limitations.

Hardware V2.0 would address these issues by implementing a verified motor driver footprint, improving electrical test accessibility, adding additional header pins, verifying the external debug LED, improving thermal management, and validating the motor protection circuitry.

A structured hardware testing procedure would also be implemented to verify each electrical function independently before complete system integration.

The proposed improvements demonstrate how lessons learned from the original hardware development process can be applied to a future engineering design iteration.

Hardware V2.0 represents a proposed future revision rather than a manufactured or experimentally validated second PCB.
