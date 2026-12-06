---
title: Component Selection
---

# Component Selection

## Overview

The purpose of this component selection assignment is to research, compare, and select electrical and electromechanical components for my subsystem of Team 101's Automatic Pet Food Dispenser.

My subsystem is responsible for controlling the food dispensing mechanism. It includes a DC gearmotor, H-bridge motor driver, microcontroller, voltage regulator, and external power supply.

Each component was evaluated based on electrical specifications, compatibility, cost, availability, ease of implementation, and suitability for the overall product requirements.

The subsystem uses the PIC18F57Q43 Curiosity Nano microcontroller to receive automatic dispensing requests from the team's control subsystem and manual activation requests from a pushbutton.

The original design uses a 12V DC power supply for the motor and a regulated 5V supply for the control electronics. During PCB assembly and testing, changes were made to the motor driver selection due to physical footprint compatibility issues.

## Final Major Component Summary

| Component | Manufacturer | Part Number | Specifications | Purpose |
|---|---|---|---|---|
| Microcontroller | Microchip | PIC18F57Q43 Curiosity Nano | 8-bit PIC microcontroller | Processes dispensing requests and generates control signals |
| DC Gearmotor | DFRobot | FIT0492-B | 12V, 100 RPM | Drives the food dispensing mechanism |
| Original H-Bridge | Texas Instruments | DRV8874PWPR | 4.5V–37V, 6A peak | Original motor driver selection |
| Replacement H-Bridge | Fairchild Semiconductor | FAN8100N | 1.8V–9V, 1.5A peak per channel | Attempted replacement during prototype testing |
| Voltage Regulator | STMicroelectronics | L7805CV | 5V, up to 1.5A | Provides regulated power to the control electronics |
| External Power Supply | TT Electronics | PSAW65I-12-B1 | 12V, 5A, 60W | Original main DC power supply |

The major components were selected to support automatic and manual dispensing, sufficient mechanical torque, regulated power delivery, affordability, and integration with the other team subsystems.

---

## 1. DC Motor

**Subsystem: Food Dispensing Mechanism**

The DC motor provides the mechanical motion required to operate the Automatic Pet Food Dispenser. The motor is intended to rotate the dispensing mechanism to release food in controlled amounts.

A 12V geared DC motor was preferred because it provides useful torque, a manageable rotational speed, and a mechanical structure suitable for moving the dispensing mechanism.

The motor selection was based on operating voltage, speed, torque, physical size, current requirements, cost, and compatibility with the motor driver.

### Component Comparison

| Solution | Pros | Cons |
|---|---|---|
| **Option 1: DFRobot FIT0492-B 12V Metal Gearmotor** <br> **Manufacturer:** DFRobot <br> **Part Number:** FIT0492-B <br> **Operating Voltage:** 12V <br> **No-Load Speed:** 100 RPM <br> **Rated Torque:** 686.5 mN·m (approximately 7 kg·cm) <br> **Gear Ratio:** 100:1 <br> **Motor Diameter:** 37 mm <br> **Output Shaft:** 6 mm <br> **Price:** $11.90 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/dfrobot/FIT0492-B/7087168) <br> [Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/7153/FIT0492-B.pdf) <br> <img width="200" height="200" alt="DFRobot FIT0492-B" src="https://github.com/user-attachments/assets/358590ee-fbfc-4922-9748-174fbea285e8" /> | - Compatible with the original 12V power system. <br> - 100 RPM provides a reasonable speed for controlled dispensing. <br> - Metal gearbox provides increased output torque. <br> - Rated torque of approximately 7 kg·cm. <br> - 6 mm shaft allows mechanical integration. <br> - Affordable and available through DigiKey. | - Requires a separate motor driver. <br> - Motor stall current must be considered. <br> - Larger motor requires more mounting space. <br> - Requires a suitable mounting bracket and shaft coupler. |
| **Option 2: DFRobot FIT0492-A 12V Metal Gearmotor** <br> **Manufacturer:** DFRobot <br> **Part Number:** FIT0492-A <br> **Operating Voltage:** 12V <br> **No-Load Speed:** 50 RPM <br> **Rated Torque:** 883 mN·m (approximately 9 kg·cm) <br> **Motor Diameter:** 37 mm <br> **Price:** $11.90 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/dfrobot/FIT0492-A/7087165) <br> [Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/2235/FIT0492-A_Web.pdf) <br> <img width="200" height="200" alt="DFRobot FIT0492-A" src="https://github.com/user-attachments/assets/bac56521-578c-44f5-b0ce-acb63e1e7f1e" /> | - Higher rated torque than the FIT0492-B. <br> - Slower rotation may improve dispensing control. <br> - Metal gearbox is suitable for mechanical actuation. <br> - Compatible with a 12V supply. <br> - Same listed price as the FIT0492-B. | - Slower speed may increase dispensing time. <br> - Requires mechanical mounting space. <br> - Stall current must be considered. <br> - Higher torque may not be necessary. |
| **Option 3: Seeed Studio 114090046 DC Gearmotor** <br> **Manufacturer:** Seeed Technology <br> **Part Number:** 114090046 <br> **Operating Voltage:** 6V–12V <br> **Rated Torque:** 137.3 mN·m (approximately 1.4 kg·cm) <br> **Price:** $5.20 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/114090046/10385097) <br> [Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/694/114090046_Web.pdf) <br> <img width="200" height="200" alt="Seeed Studio DC Gearmotor" src="https://github.com/user-attachments/assets/4421b90a-1931-4197-93d6-db294454ef89" /> | - Lowest price among the three options. <br> - Supports operation within a 6V–12V range. <br> - Suitable for lightweight mechanical movement. | - Much lower rated torque than the DFRobot motors. <br> - May not provide sufficient force to move the dispensing mechanism. <br> - Speed is not specified in the referenced listing. <br> - Less suitable for a larger dispensing mechanism. |

### Final Selection

**Selected Component: Option 1 – DFRobot FIT0492-B 12V Metal Gearmotor**

- **Manufacturer:** DFRobot
- **Manufacturer Part Number:** FIT0492-B
- **Motor Type:** Brushed DC Gearmotor
- **Operating Voltage:** 12V DC
- **No-Load Speed:** 100 RPM
- **Rated Torque:** 686.5 mN·m (approximately 7 kg·cm)
- **Gear Ratio:** 100:1
- **Motor Diameter:** 37 mm
- **Output Shaft:** 6 mm
- **Previously Researched Unit Price:** $11.90
- **Supplier:** DigiKey

### Rationale

The DFRobot FIT0492-B 12V Metal Gearmotor was selected for the Automatic Pet Food Dispenser because it provides a good balance of rotational speed, output torque, mechanical size, and cost.

The motor operates at a rated voltage of 12V and has a no-load speed of approximately 100 RPM. This speed was selected to support controlled movement of the dispensing mechanism without requiring excessively fast rotation.

The motor provides a rated torque of approximately 7 kg·cm. Its metal gearbox increases the available output torque while reducing rotational speed, making it suitable for consideration in a mechanical food dispensing system.

Compared with the DFRobot FIT0492-A, the selected motor provides a higher rotational speed while maintaining substantial rated torque.

Compared with the Seeed Studio 114090046, the FIT0492-B provides significantly greater rated torque, making it a more suitable candidate for the dispensing mechanism.

The motor's 37 mm diameter and 6 mm output shaft also support integration into the mechanical dispensing assembly.

During testing of the replacement motor driver, a reduced 9V supply was used instead of the original 12V supply. This reduced voltage was necessary because of the voltage limitations of the replacement H-bridge.

The FIT0492-B remains the selected motor for the final design. However, successful dispensing performance with the replacement driver was not established during testing.

### Contribution to Product Requirements

- Provides mechanical motion for food dispensing.
- Supports controlled rotation of the dispensing mechanism.
- Provides geared output torque for mechanical actuation.
- Supports integration with the motor control subsystem.
- Maintains a relatively affordable component cost.

---

## 2. H-Bridge Motor Driver

**Subsystem: DC Motor Control**

The H-bridge motor driver provides an interface between the PIC18F57Q43 Curiosity Nano microcontroller and the DC motor used in the Automatic Pet Food Dispenser.

The motor driver receives low-current digital control signals from the microcontroller and delivers the electrical power required by the motor.

The selected DFRobot FIT0492-B motor has a rated operating voltage of 12V. Therefore, the original H-bridge selection was based on compatibility with a 12V supply, sufficient output current, protection features, and compatibility with the microcontroller's digital outputs.

### Component Comparison

| Solution | Pros | Cons |
|---|---|---|
| **Option 1: Fairchild FAN8100N** <br> **Manufacturer:** Fairchild Semiconductor <br> **Part Number:** FAN8100N <br> **Motor Supply:** 1.8V–9V <br> **Peak Current:** 1.5A per channel <br> **Package:** 12-DIP <br> [DigiKey Product](https://www.digikey.com/en/products/detail/fairchild-semiconductor/FAN8100N/11558200) <br> [Datasheet](https://rocelec.widen.net/view/pdf/1pizbjqffm/FAIRS23777-1.pdf?t.download=true&u=5oefqw) <br> <img width="200" height="200" alt="FAN8100N Motor Driver" src="https://github.com/user-attachments/assets/45896ea9-9cc2-474c-bbe5-754e1306a7a2" /> | - Previously used in the initial KiCad schematic. <br> - Through-hole package is easy to solder. <br> - Integrated motor driver reduces external circuitry. <br> - Easier to connect using external jumper wires. | - Maximum recommended motor supply is only 9V. <br> - Cannot operate the selected motor at its rated 12V supply. <br> - Limited output current compared with newer drivers. <br> - Obsolete component is less suitable for a new design. |
| **Option 2: Texas Instruments DRV8876PWPR** <br> **Manufacturer:** Texas Instruments <br> **Part Number:** DRV8876PWPR <br> **Motor Supply:** 4.5V–37V <br> **Peak Output Current:** 3.5A <br> **Package:** 16-HTSSOP <br> **Price:** $2.07 each <br> [DigiKey Product](https://www.digikey.com/en/products/result?keywords=DRV8876PWPR) <br> [Datasheet](https://www.ti.com/lit/ds/symlink/drv8876.pdf) <br> <img width="200" height="200" alt="DRV8876 Motor Driver" src="https://github.com/user-attachments/assets/76256b1a-f6ff-438d-bd7c-86005146f44b" /> | - Supports 12V motor operation. <br> - Compatible with 3.3V and 5V logic inputs. <br> - Integrated current sensing and regulation. <br> - Includes overcurrent and thermal protection. <br> - Supports PWM and bidirectional motor operation. | - Lower peak current than the DRV8874. <br> - Motor stall current must be considered. <br> - Surface-mount package is harder to solder manually. <br> - Requires PCB layout and thermal design considerations. |
| **Option 3: Texas Instruments DRV8874PWPR** <br> **Manufacturer:** Texas Instruments <br> **Part Number:** DRV8874PWPR <br> **Motor Supply:** 4.5V–37V <br> **Peak Output Current:** 6A <br> **Package:** 16-HTSSOP <br> [DigiKey Product](https://www.digikey.com/en/products/result?keywords=DRV8874PWPR) <br> [Manufacturer Datasheet](https://www.ti.com/lit/ds/symlink/drv8874.pdf) <br> <img width="200" height="200" alt="DRV8874 Motor Driver" src="https://github.com/user-attachments/assets/da58d501-2be9-4a43-bfd7-b6bcd0901c54" /> | - Supports the selected 12V motor supply. <br> - Higher 6A peak current capability than the DRV8876. <br> - Compatible with 3.3V and 5V logic. <br> - Integrated current sensing and regulation. <br> - Includes overcurrent, undervoltage, and thermal protection. <br> - Supports PWM speed control and motor direction control. | - Surface-mount package requires careful soldering. <br> - Thermal pad requires appropriate PCB copper and vias. <br> - More complicated PCB layout. <br> - 6A is a peak rating rather than a continuous current rating. <br> - Requires an accurate PCB footprint. |

### Original Component Selection

**Selected Component: Option 3 – Texas Instruments DRV8874PWPR**

- **Manufacturer:** Texas Instruments
- **Manufacturer Part Number:** DRV8874PWPR
- **Motor Driver Type:** Integrated Brushed DC H-Bridge
- **Operating Supply Voltage:** 4.5V–37V
- **Planned Motor Supply:** 12V DC
- **Peak Output Current:** 6A
- **Control Logic:** Compatible with 3.3V and 5V logic
- **Package:** 16-HTSSOP
- **Supplier:** DigiKey

### Original Selection Rationale

The Texas Instruments DRV8874PWPR was originally selected because it supports the required 12V motor supply, provides a relatively high peak output current, and includes integrated protection features.

Its 6A peak output current capability provides greater current-handling capacity than the DRV8876, although the continuous current capability depends on thermal conditions.

The DRV8874 also includes current sensing, current regulation, overcurrent protection, undervoltage protection, and thermal protection.

These features were considered important because the food dispensing mechanism may experience increased mechanical loading during startup or when food becomes jammed.

The motor driver was also selected because its digital control inputs are compatible with the PIC18F57Q43 Curiosity Nano.

Compared with the FAN8100N, the DRV8874 supports the higher motor supply voltage required by the selected motor.

Compared with the DRV8876, the DRV8874 provides a higher peak output current rating and lower combined high-side and low-side MOSFET on-resistance.

### Final Prototype Replacement

**Replacement Component: Option 1 – Fairchild FAN8100N**

- **Manufacturer:** Fairchild Semiconductor
- **Manufacturer Part Number:** FAN8100N
- **Motor Driver Type:** Dual H-Bridge Motor Driver
- **Motor Supply Voltage:** 1.8V–9V
- **Peak Output Current:** 1.5A per channel
- **Package:** 12-DIP
- **Testing Supply Voltage:** 9V DC

[DigiKey Product](https://www.digikey.com/en/products/detail/fairchild-semiconductor/FAN8100N/11558200)

[Manufacturer Datasheet](https://rocelec.widen.net/view/pdf/1pizbjqffm/FAIRS23777-1.pdf?t.download=true&u=5oefqw)

<img width="200" height="200" alt="FAN8100N Motor Driver" src="https://github.com/user-attachments/assets/45896ea9-9cc2-474c-bbe5-754e1306a7a2" />

### Final Selection Rationale and Design Changes

During PCB assembly, a physical compatibility issue was identified between the DRV8874 surface-mount package and the footprint implemented on the manufactured PCB.

The physical size and pin spacing of the purchased motor driver did not match the PCB mounting arrangement, preventing direct installation of the component.

Due to the limited time available for manufacturing and testing, the FAN8100N was attempted as a replacement motor driver. Its through-hole package made it easier to connect using external jumper wires.

The FAN8100N has a lower motor supply voltage limit and lower peak current capability than the originally selected DRV8874. Therefore, a reduced 9V power supply was used during replacement testing.

The replacement also required changes to the external wiring because the FAN8100N does not share the same pinout or control interface as the DRV8874.

Although the FAN8100N was attempted as a temporary replacement, successful motor operation was not established during testing.

The DRV8874 remains the preferred electrical solution for a future hardware revision because of its compatibility with the rated 12V motor supply and integrated current regulation and protection features.

A future PCB revision should use the correct manufacturer footprint and verify the physical component dimensions before manufacturing.

### Contribution to Product Requirements

- Provides an interface between the microcontroller and motor.
- Allows low-current digital signals to control a higher-current load.
- Supports the intended automatic and manual motor activation.
- Supports controlled operation of the dispensing mechanism.
- Provides a basis for implementing motor protection.
- Reduces the need for external switching components.

---

## 3. Linear Voltage Regulator

**Subsystem: 5V Power Regulation**

The linear voltage regulator converts the main DC power supply voltage into a regulated 5V output for the microcontroller and associated digital control circuitry.

The original power system was designed to use a 12V DC input. The motor receives power through the H-bridge driver, while the linear regulator provides 5V for the low-power control electronics.

The voltage regulator selection was based on input voltage compatibility, output voltage, current capability, cost, availability, thermal performance, and ease of PCB assembly.

### Component Comparison

| Solution | Pros | Cons |
|---|---|---|
| **Option 1: Texas Instruments LM7805CT/NOPB** <br> **Manufacturer:** Texas Instruments <br> **Part Number:** LM7805CT/NOPB <br> **DigiKey Part Number:** 296-47192-ND <br> **Output Voltage:** 5V <br> **Maximum Input Voltage:** 35V <br> **Rated Output Current:** 1.5A <br> **Package:** TO-220-3 <br> **Price:** $1.86 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/texas-instruments/LM7805CT-NOPB/3901929) <br> [Datasheet](https://www.ti.com/lit/ds/symlink/lm7800.pdf) <br> <img width="200" height="200" alt="LM7805 Voltage Regulator" src="https://github.com/user-attachments/assets/a0fd38ea-062e-497a-b857-61c144023200" /> | - Produces a regulated 5V output. <br> - Compatible with a 12V input supply. <br> - Supports up to 1.5A under appropriate thermal conditions. <br> - Includes overcurrent and thermal protection. <br> - Through-hole package simplifies assembly. | - Generates heat during voltage conversion. <br> - May require a heatsink. <br> - Less efficient than a switching regulator. <br> - Listed as temporarily out of stock during initial research. |
| **Option 2: STMicroelectronics L7805CV** <br> **Manufacturer:** STMicroelectronics <br> **Part Number:** L7805CV <br> **DigiKey Part Number:** 497-1443-5-ND <br> **Output Voltage:** 5V <br> **Maximum Input Voltage:** 35V <br> **Rated Output Current:** 1.5A <br> **Package:** TO-220 <br> **Price:** $1.08 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) <br> [Datasheet](https://www.st.com/content/ccc/resource/technical/document/datasheet/41/4f/b3/b0/12/d4/47/88/CD00000444.pdf/files/CD00000444.pdf/jcr:content/translations/en.CD00000444.pdf) <br> <img width="200" height="200" alt="L7805CV Voltage Regulator" src="https://github.com/user-attachments/assets/de6a5caa-0d68-4a10-94dd-355ba2832c44" /> | - Regulated 5V output. <br> - Compatible with a 12V input. <br> - Rated for up to 1.5A with adequate cooling. <br> - Through-hole package is easy to solder. <br> - Lower price than the Texas Instruments option. <br> - Available through DigiKey. | - Generates heat during voltage conversion. <br> - May require a heatsink. <br> - Requires appropriate filtering capacitors. <br> - Thermal performance must be considered. |
| **Option 3: onsemi MC7805CTG** <br> **Manufacturer:** onsemi <br> **Part Number:** MC7805CTG <br> **DigiKey Part Number:** MC7805CTGOS-ND <br> **Output Voltage:** 5V <br> **Maximum Input Voltage:** 35V <br> **Rated Output Current:** 1A <br> **Package:** TO-220 <br> **Price:** $1.01 <br> [DigiKey Product](https://www.digikey.com/en/products/detail/onsemi/MC7805CTG/919333) <br> [Datasheet](https://www.onsemi.com/pdf/datasheet/mc7800-d.pdf) <br> <img width="200" height="200" alt="MC7805CTG Voltage Regulator" src="https://github.com/user-attachments/assets/765bbd75-7e87-4f8e-a53e-491bd16cc4d5" /> | - Produces a regulated 5V output. <br> - Supports 12V input operation. <br> - Through-hole package simplifies PCB assembly. <br> - Lowest researched cost among the three options. <br> - Available through DigiKey. | - Lower rated output current than the other options. <br> - Generates heat when converting 12V to 5V. <br> - Requires appropriate thermal considerations. <br> - May require additional cooling. |

### Final Selection

**Selected Component: Option 2 – STMicroelectronics L7805CV**

- **Manufacturer:** STMicroelectronics
- **Manufacturer Part Number:** L7805CV
- **Regulator Type:** Positive Linear Voltage Regulator
- **Maximum Input Voltage:** 35V
- **Original Input Voltage:** 12V DC
- **Testing Input Voltage:** 9V DC
- **Output Voltage:** 5V DC
- **Rated Output Current:** Up to 1.5A, subject to thermal limitations
- **Package:** TO-220 Through-Hole
- **Previously Researched Unit Price:** $1.08
- **Supplier:** DigiKey

[DigiKey Product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964)

[Manufacturer Datasheet](https://www.st.com/content/ccc/resource/technical/document/datasheet/41/4f/b3/b0/12/d4/47/88/CD00000444.pdf/files/CD00000444.pdf/jcr:content/translations/en.CD00000444.pdf)

<img width="200" height="200" alt="Selected L7805CV Voltage Regulator" src="https://github.com/user-attachments/assets/de6a5caa-0d68-4a10-94dd-355ba2832c44" />

### Rationale

The STMicroelectronics L7805CV was selected for the final hardware design because it provides a regulated 5V output for the PIC18F57Q43 Curiosity Nano and associated digital control circuitry.

The regulator is compatible with the original 12V DC power supply and was retained during testing with the reduced 9V supply.

Compared with the Texas Instruments LM7805CT/NOPB, the L7805CV provides similar voltage regulation functionality at a lower previously researched component price.

Compared with the onsemi MC7805CTG, the L7805CV provides a higher nominal output current rating under appropriate thermal conditions.

The TO-220 through-hole package simplifies manual soldering and PCB assembly. It also allows a heatsink to be installed if additional cooling is required.

### Contribution to Product Requirements

- Provides regulated 5V power for the control electronics.
- Supports reliable microcontroller operation.
- Separates the motor supply voltage from the logic voltage.
- Simplifies PCB assembly through a through-hole package.
- Provides an affordable power regulation solution.
- Supports operation from the original external DC power supply.

---

## 4. External Power Supply

**Subsystem: Main DC Power Supply**

The external power supply converts AC electricity from a standard household wall outlet into regulated DC power for the Automatic Pet Food Dispenser.

The original power supply was selected to provide sufficient voltage and current for the DC motor, H-bridge motor driver, and low-voltage control electronics.

The selected DFRobot FIT0492-B motor operates at a rated voltage of 12V. The original DRV8874 H-bridge motor driver was intended to control the motor, while the L7805CV linear voltage regulator provides regulated 5V power for the control circuitry.

### Component Comparison

| Solution | Pros | Cons |
|---|---|---|
| **Option 1: MEAN WELL SGA60U12-P1J** <br> **Manufacturer:** MEAN WELL <br> **Part Number:** SGA60U12-P1J <br> **Output Voltage:** 12V DC <br> **Output Current:** 5A <br> **Output Power:** 60W <br> **Type:** Wall-Mount AC/DC Adapter <br> **Plug:** US Wall Plug <br> **Price:** $27.79 each <br> [DigiKey Product](https://www.digikey.com/en/products/result?keywords=SGA60U12-P1J) <br> [Manufacturer Information](https://www.meanwellusa.com/upload/pdf/SGA60U/SGA60U-spec.pdf) <br> <img width="200" height="200" alt="MEAN WELL Power Supply" src="https://github.com/user-attachments/assets/ce5f9e25-85b6-4b2a-863e-b2f0691cf6d4" /> | - Provides regulated 12V DC power. <br> - Supplies up to 5A and 60W. <br> - Plugs directly into a standard US wall outlet. <br> - No separate AC power cord required. <br> - Suitable for powering a 12V motor system. | - More expensive than alternative adapters. <br> - Larger wall-mounted adapter may block nearby outlets. <br> - Connector compatibility must be verified. <br> - Motor stall current must be considered. |
| **Option 2: TT Electronics PSAW65I-12-B1** <br> **Manufacturer:** TT Electronics / Power Partners <br> **Part Number:** PSAW65I-12-B1 <br> **Output Voltage:** 12V DC <br> **Output Current:** 5A <br> **Output Power:** 60W <br> **Type:** Wall-Mount AC/DC Adapter <br> **Plug:** US Wall Plug <br> **Price:** $21.59 <br> [DigiKey Product](https://www.digikey.com/en/products/result?keywords=PSAW65I-12-B1) <br> [Datasheet](https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/PSAW65i.pdf) <br> <img width="200" height="200" alt="TT Electronics Power Supply" src="https://github.com/user-attachments/assets/19e5f357-3304-4d21-b6ed-b83167a764a1" /> | - Provides the required 12V DC output. <br> - Supplies up to 5A of current. <br> - Plugs directly into a standard US wall outlet. <br> - Does not require a separate AC power cord. <br> - Provides up to 60W of output power. <br> - Reasonable researched price. | - Larger than lower-power wall adapters. <br> - May block an adjacent wall outlet. <br> - Barrel connector dimensions and polarity must be verified. <br> - Motor startup and stall current must be considered. |
| **Option 3: Adafruit Industries 4880** <br> **Manufacturer:** Adafruit Industries <br> **Part Number:** 4880 <br> **Output Voltage:** Adjustable, 3V–12V DC <br> **Maximum Output Current:** 5A <br> **Maximum Output Power at 12V:** 60W <br> **Type:** External AC/DC Desktop Adapter <br> **AC Connection:** US Wall Plug with Cord <br> **DC Connector:** 5.5mm OD × 2.1mm ID Barrel Plug <br> **Polarity:** Center Positive <br> **Price:** $17.50 <br> [DigiKey Product](https://www.digikey.com/en/products/result?keywords=4880%20Adafruit) <br> <img width="200" height="200" alt="Adafruit Adjustable Power Supply" src="https://github.com/user-attachments/assets/4da8b99c-8676-4ffb-a0f6-642bda7ea254" /> | - Available through DigiKey. <br> - Supports 12V operation. <br> - Provides up to 5A of current. <br> - Uses a common center-positive barrel connector. <br> - Adjustable output voltage provides flexibility. <br> - Lower researched price. | - Does not plug directly into the outlet as a single wall-mounted unit. <br> - Adjustable voltage must be set correctly. <br> - Incorrect voltage selection may damage components. <br> - Motor stall current must be considered. |

### Final Selection

**Selected Component: Option 2 – TT Electronics PSAW65I-12-B1**

- **Manufacturer:** TT Electronics / Power Partners
- **Manufacturer Part Number:** PSAW65I-12-B1
- **Power Supply Type:** Wall-Mount AC/DC Adapter
- **Output Voltage:** 12V DC
- **Maximum Output Current:** 5A
- **Maximum Output Power:** 60W
- **AC Connection:** Direct US Wall Plug
- **Previously Researched Unit Price:** $21.59
- **Supplier:** DigiKey

### Rationale

The TT Electronics PSAW65I-12-B1 was selected as the original external power supply for the Automatic Pet Food Dispenser because it provides the required 12V DC output while plugging directly into a standard US wall outlet.

The adapter has a rated output of 12V at 5A, allowing it to provide up to 60W of electrical power.

The original design distributes the 12V supply to the DRV8874 motor driver and the L7805CV voltage regulator.

The motor driver provides power to the DC motor, while the voltage regulator provides regulated 5V power to the microcontroller and associated control circuitry.

Compared with the MEAN WELL SGA60U12-P1J, the selected adapter provides a similar output voltage and current rating at a lower previously researched price.

Compared with the Adafruit 4880 adjustable power supply, the fixed-voltage TT Electronics adapter eliminates the need to manually select the output voltage.

### Final Testing Configuration

During hardware assembly, the original DRV8874 motor driver could not be directly installed because of a footprint compatibility issue.

The FAN8100N was attempted as a replacement motor driver. Because the replacement has a lower operating voltage limit, a 9V DC supply was used during testing.

The original 12V power supply remains the selected supply for the intended 12V motor system.

However, the original 12V supply must not be connected directly to the FAN8100N replacement driver.

The reduced testing voltage also means that the motor would not be expected to operate at its rated 12V speed and torque characteristics.

### Contribution to Product Requirements

- Provides power for the food dispensing mechanism.
- Supports operation from a standard household outlet.
- Provides available current capacity for motor startup.
- Supports the regulated 5V control circuitry.
- Eliminates the need for frequent battery replacement.
- Supports a convenient power connection.

---

## 5. MCC Configuration and Microcontroller Pinout

### Microcontroller Selection

The Microchip PIC18F57Q43 Curiosity Nano was selected as the primary control unit for the motor control subsystem.

The microcontroller receives digital dispensing requests from the team's control subsystem and manual activation requests from a pushbutton.

It processes these inputs and generates digital output signals intended to control the motor driver and external red debug LED.

The Curiosity Nano development board was already available for the project and did not require an additional purchase.

### MCC System Configuration

| Configuration | Selected Setting |
|---|---|
| Microcontroller | PIC18F57Q43 |
| Development Board | Curiosity Nano |
| Development Environment | MPLAB X IDE |
| Compiler | XC8 |
| Configuration Tool | MPLAB Code Configurator |
| Clock Source | HFINTOSC |
| System Clock Frequency | 4 MHz |
| Clock Divider | 1:1 |
| Control Voltage | 5V |
| Communication Method | Digital GPIO |
| Motor Control Method | Timed Digital Output |

### Final GPIO Pinout Table

| GPIO Pin | Signal Name | Direction | Signal Type | Function |
|---|---|---|---|---|
| RD0 | DISPENSE_REQ | Input | Digital, Active HIGH | Receives dispensing requests from the team control subsystem |
| RD2 | MANUAL_BTN | Input | Digital, Active LOW | Receives manual activation requests |
| RD1 | DEBUG_LED | Output | Digital, Active HIGH | Controls the external red debug LED |
| RE2 | MOTOR_IN1 | Output | Digital | Provides the motor control signal |
| RC7 | Motor_Sleep | Output | Digital | Original DRV8874 sleep control signal |

### MCC Pin Configuration

| GPIO Pin | Direction | Analog Mode | Initial Output | Internal Pull-Up |
|---|---|---|---|---|
| RD0 | Input | Disabled | N/A | Disabled |
| RD2 | Input | Disabled | N/A | Disabled |
| RD1 | Output | Disabled | LOW | Disabled |
| RE2 | Output | Disabled | LOW | Disabled |
| RC7 | Output | Disabled | LOW | Disabled |

The manual pushbutton uses an external 10kΩ pull-up resistor to maintain a HIGH logic level when the button is not pressed.

When the button is pressed, the input is connected to ground and the microcontroller detects a LOW logic level.

The DISPENSE_REQ input uses an external 10kΩ pull-down resistor to maintain a LOW logic level when no dispensing request is present.

When the team control subsystem sends a HIGH signal, the microcontroller is intended to initiate the dispensing operation.

The external red debug LED is controlled through the RD1 digital output and a current-limiting resistor.

### Microcontroller Subsystems Used

| Subsystem | Purpose |
|---|---|
| Internal Oscillator | Provides the system clock for program execution |
| Digital GPIO Inputs | Receives automatic and manual dispensing requests |
| Digital GPIO Outputs | Generates motor control and LED signals |
| Firmware Timing | Controls the intended dispensing duration using software delays |
| Programming and Debugging Interface | Supports firmware programming and troubleshooting |

### Firmware Operation

The firmware was developed using MPLAB X IDE and the XC8 compiler.

The intended firmware operation consists of the following steps:

1. Initialize the microcontroller and GPIO configuration.
2. Initialize the motor control outputs to their inactive states.
3. Monitor the DISPENSE_REQ digital input.
4. Monitor the manual pushbutton input.
5. Detect an automatic or manual dispensing request.
6. Activate the intended motor control signal.
7. Activate the external red debug LED.
8. Maintain the dispensing operation for the programmed duration of two seconds.
9. Deactivate the motor control and debug LED signals.
10. Return to monitoring the digital inputs.

The original Motor_Sleep signal is retained in the microcontroller pinout because it was part of the manufactured PCB design.

The FAN8100N replacement motor driver uses a different control interface and does not have the same dedicated sleep input as the DRV8874.

### Contribution to Product Requirements

The microcontroller supports the team's automatic pet food dispenser requirements by providing a programmable interface between the team control subsystem and the mechanical dispensing mechanism.

The digital input configuration supports both automatic and manual dispensing requests.

The programmable timing functionality allows the intended dispensing duration to be adjusted through firmware without requiring hardware modifications.

The external red debug LED provides an intended visual indication of dispensing activity and assists with hardware troubleshooting.

Successful motor operation and external LED activation were not established during the documented hardware testing.

---

## Final Component Selection Conclusion

The final component selection process considered electrical compatibility, mechanical requirements, component cost, availability, manufacturing limitations, and integration with the other team subsystems.

The PIC18F57Q43 Curiosity Nano, FIT0492-B DC gearmotor, L7805CV voltage regulator, and original 12V power supply were retained as the primary design selections.

The original DRV8874 motor driver was electrically appropriate for the intended motor system, but a footprint compatibility issue prevented direct installation on the manufactured PCB.

The FAN8100N was attempted as a temporary replacement during prototype testing. This required external jumper-wire connections and a reduced 9V power supply.

The experience gained during component selection, PCB manufacturing, assembly, and testing identified several opportunities for improving future hardware revisions.

These improvements include verifying component footprints before manufacturing, providing additional power and signal test points, improving motor driver integration, and simplifying hardware troubleshooting.

These improvements are discussed further in the Hardware V2.0 section of the individual datasheet.
