
# Schematic Design

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Electrical Schematic Design
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Electrical Hardware
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## Introduction

The electrical schematic for the Gripper Actuation Node was developed using KiCad. The design integrates power distribution, voltage regulation, motor control, microcontroller connections, protection circuitry, debugging features, and communication interfaces.

The primary purpose of the electrical design is to control the DC gearmotor responsible for opening and closing the robotic gripper while supporting communication with other subsystems.

Throughout the semester, the schematic underwent several revisions to accommodate component availability, electrical requirements, and hardware integration.

---

## 1. Final Schematic Revision

![Final Electrical Schematic](final-schematic.png)

*Figure 1. Latest electrical schematic revision for the Gripper Actuation Node.*

The schematic is organized into eight functional sections:

- Power input and protection.
- 5 V voltage regulation.
- PIC18F57Q43 Curiosity Nano.
- H-bridge motor driver.
- Overload detection and analog signal conditioning.
- Debugging system.
- Power and signal headers.
- Expansion and communication connectors.

The latest schematic includes proposed improvements that may not be physically implemented on the manufactured PCB.

### Downloadable Design Files

- [Download Final Schematic PDF](final-schematic.pdf)
- [Download Editable KiCad Schematic and PCB Files](final-kicad-project.zip)

The ZIP archive contains the editable KiCad schematic and PCB layout files.

---

## 2. Electrical System Overview

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 12px; margin: 20px 0;">

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">12 V</strong><br>
Motor Supply
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">5 V</strong><br>
Logic Supply Design
</div>

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">PWM</strong><br>
Motor Control
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">UART2</strong><br>
Communication
</div>

</div>

---

## 3. Power Input and Protection

The power input circuit provides electrical power to the Gripper Actuation Node through an external DC power connector.

A fuse is connected in series with the input supply to provide protection against excessive current.

| Component | Reference | Function |
| :--- | :--- | :--- |
| DC Power Connector | J1 | External power input |
| Polyfuse | F1 | Input overcurrent protection |
| Motor Power Rail | +12 V | Motor driver power supply |
| Ground | GND | Common electrical reference |

The fuse rating must be selected according to the motor operating current, startup current, power supply capacity, and PCB current limitations.

---

## 4. Voltage Regulation Circuit

The voltage regulation circuit is designed to convert the 12 V input supply into a regulated 5 V supply for compatible logic circuitry.

The LM7805 linear voltage regulator was selected during the design process.

| Component | Reference | Function |
| :--- | :--- | :--- |
| Voltage Regulator | U4 | 5 V voltage regulation |
| Input Capacitor | C1 | Input voltage filtering |
| Output Capacitor | C2 | Output voltage filtering |

The input and output capacitors support power supply stability and reduce electrical noise.

The approximate power dissipated by the linear voltage regulator is calculated using:

**Power Dissipation = (Input Voltage - Output Voltage) × Load Current**

For a 12 V input and 5 V output:

**Power Dissipation = 7 V × Load Current**

A switching voltage regulator could improve power efficiency and reduce heat generation in a future hardware revision.

---

## 5. PIC18F57Q43 Microcontroller

The PIC18F57Q43 Curiosity Nano serves as the main controller of the Gripper Actuation Node.

The microcontroller is responsible for generating motor direction signals, controlling PWM duty cycle, managing motor operation timing, and supporting UART communication.

### Final MCC Pin Configuration

| PIC Pin | Signal | Direction | Function |
| :--- | :--- | :--- | :--- |
| RA4 | SENSOR_IN | Input | Sensor interface |
| RE2 | ENCODER_IN | Input | Encoder interface |
| RA5 | DIR_2 | Output | Motor direction control |
| RA6 | DIR_1 | Output | Motor direction control |
| RA7 | PWM_OUT | Output | Software-controlled PWM |
| RD2 | UART2_TX | Output | Serial transmission |
| RD3 | UART2_RX | Input | Serial reception |

These pin assignments represent the final MPLAB Code Configurator configuration.

The sensor and encoder inputs provide opportunities for future feedback control. Closed-loop operation requires additional firmware development and verification.

---

## 6. Original H-Bridge Motor Driver

The manufactured PCB was originally designed to accommodate the L298HN H-bridge motor driver.

The H-bridge allows the direction of current through the DC motor to be controlled, supporting forward and reverse operation.

The original motor driver circuit includes:

- Motor power supply connections.
- Logic power supply connections.
- Direction control inputs.
- PWM enable control.
- Motor output connections.
- External flyback protection diodes.
- Power supply decoupling capacitors.

The protection diodes are intended to limit voltage transients generated by the inductive motor load.

However, the L298HN was not available within the required project timeline and was not installed in the final prototype.

---

## 7. Final Motor Driver Implementation

### FAN8100N H-Bridge

![FAN8100N External Breadboard](fan8100n-breadboard.png)

*Figure 2. External FAN8100N motor driver breadboard assembly.*

Due to component delivery constraints, the FAN8100N was selected as an alternative motor driver.

The replacement motor driver was installed on an external breadboard and connected to the custom PCB using jumper wires.

This modification allowed hardware development to continue without manufacturing an entirely new PCB.

### External Motor Driver Wiring

![External Motor Driver Wiring](motor-driver-wiring.png)

*Figure 3. Electrical connections between the custom PCB and external motor driver.*

The replacement motor driver receives control signals from the PIC18F57Q43 microcontroller.

| Control Signal | PIC Pin | Purpose |
| :--- | :--- | :--- |
| PWM_OUT | RA7 | Adjusts commanded motor duty cycle |
| DIR_1 | RA6 | Motor direction control |
| DIR_2 | RA5 | Motor direction control |
| GND | Ground | Common electrical reference |

The FAN8100N and L298HN have different pin configurations. Therefore, the replacement motor driver required separate electrical connections rather than a direct pin-for-pin replacement.

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Engineering Design Modification</strong>

<p>
The manufactured PCB was designed for the L298HN motor driver. The final prototype instead uses the FAN8100N on an external breadboard.
</p>

<p>
This modification demonstrates the importance of adapting hardware designs to component availability and practical engineering constraints.
</p>

</div>

---

## 8. DC Gearmotor

The final actuator selected for the Gripper Actuation Node is an ES Motor DC gearmotor with an integrated encoder.

| Specification | Description |
| :--- | :--- |
| Manufacturer | ES Motor |
| Model | 25SG-370CA-78-EN |
| Rated Voltage | 12 V DC |
| Rated Speed | 108 RPM |
| Motor Type | DC Gearmotor |
| Encoder | Integrated |
| Control Method | H-Bridge and PWM |

The gearmotor provides mechanical movement for the robotic gripping system.

Motor direction is controlled through the H-bridge, while PWM adjusts the commanded motor duty cycle.

The integrated encoder provides the capability for future speed and position feedback.

---

## 9. Debugging System

The debugging system includes LED indicators, current-limiting resistors, a pushbutton, and electrical test points.

These components are intended to assist with hardware troubleshooting and monitoring system conditions.

### LED Indicators

| LED | Color | Intended Function |
| :--- | :--- | :--- |
| D1 | Green | System power indication |
| D2 | Red | Motor activity indication |
| D3 | Yellow | Motor overload indication |

The green LED is connected to the 5 V supply to indicate the presence of logic power.

The revised design proposes connecting the red and yellow LEDs to independent microcontroller GPIO outputs.

The red LED can indicate commanded motor operation, while the yellow LED can indicate an overload condition when supported by a functioning current-sensing circuit and corresponding firmware.

Each LED uses a 330-ohm current-limiting resistor.

The independent GPIO-controlled indicators are proposed improvements unless physically implemented and tested.

### Debugging Pushbutton

The debugging pushbutton circuit consists of:

| Component | Reference | Value |
| :--- | :--- | :--- |
| Pushbutton | SW1 | Momentary switch |
| Pull-up Resistor | R3 | 10 kΩ |
| Debounce Capacitor | C8 | 0.1 µF |

The pull-up resistor establishes a defined logic level, while the capacitor helps reduce mechanical switching noise.

The pushbutton requires a connection to a microcontroller input and corresponding firmware to function as a debugging input.

---

## 10. Overload Detection Circuit

The schematic includes an MCP6001 operational amplifier circuit intended for analog signal conditioning and motor overload detection.

Motor current monitoring can provide additional protection by identifying excessive current during motor operation.

A complete overload detection system requires:

- A motor current-sensing circuit.
- Appropriate signal amplification.
- A defined overload threshold.
- Microcontroller input configuration.
- Motor shutdown logic.
- Visual overload indication.
- Electrical testing and verification.

The proposed yellow LED can provide a visual indication when an overload condition is detected.

Overload detection requires further circuit development and testing before it can be considered an operational feature.

---

## 11. Test Points

Test points were incorporated into the schematic to support electrical measurements and troubleshooting.

| Test Point | Intended Signal | Purpose |
| :--- | :--- | :--- |
| TP1 | +5 V | Verify logic supply voltage |
| TP2 | GND | Ground reference |
| TP3 | PWM_OUT | Observe PWM signal |
| TP4 | Direction Signal | Observe motor direction control |
| TP5 | +12 V | Verify motor supply voltage |
| TP6 | SENSOR_IN | Monitor sensor signal |
| TP7 | OVERLOAD_ALERT | Monitor proposed overload signal |

The test points allow electrical signals to be inspected using a digital multimeter or oscilloscope.

Additional test points for both direction signals and UART communication could improve future hardware troubleshooting.

---

## 12. Power and Expansion Connectors

The schematic includes connectors for power distribution, external signals, and subsystem communication.

| Connector | Intended Function |
| :--- | :--- |
| J1 | External DC power input |
| J2 | Inter-subsystem communication |
| J3 | Sensor and expansion connections |
| J4 | 5 V power output |
| J5 | 12 V motor power connection |

The connectors provide accessible electrical connections between the custom PCB and external hardware.

The final communication connector must be verified against the team's required pin assignments, including the designated ground connection.

---

## 13. UART Communication

UART2 was configured to support communication between the Gripper Actuation Node and the team's Bus Master and User Interface Node.

The communication interface was developed to transmit motor operation information to Sakiya's board.

| UART Signal | PIC Pin | Function |
| :--- | :--- | :--- |
| UART2_TX | RD2 | Transmits serial information |
| UART2_RX | RD3 | Receives serial information |
| GND | Common Ground | Shared electrical reference |

The intended transmitted information includes:

- Motor forward operation.
- Motor reverse operation.
- Motor stop status.
- Commanded PWM duty cycle.

Successful UART communication requires compatible baud rates, compatible logic voltage levels, correct TX-to-RX connections, and a common ground.

The UART interface was configured and investigated during hardware troubleshooting. Reliable communication between both nodes requires end-to-end verification.

---

## 14. Original Schematic and Design Evolution

### Initial Electrical Schematic

![Original Electrical Schematic](Schematic%20Design.png)

*Figure 4. Original electrical schematic developed during the initial design stage.*

### Previous Schematic Revision

![Previous Schematic Revision](new_schematic.png)

*Figure 5. Previous electrical schematic revision developed during the semester.*

The electrical design evolved throughout the semester as component availability, hardware requirements, and electrical connections changed.

### Design Comparison

| Design Element | Original Design | Final Prototype or Proposed Improvement |
| :--- | :--- | :--- |
| Motor Driver | L298HN | External FAN8100N |
| Motor Selection | Pololu 25D | ES Motor DC Gearmotor |
| Motor Driver Integration | Integrated PCB | External breadboard |
| Motor Control | Original GPIO assignments | RA5, RA6 and RA7 in MCC |
| Communication | Proposed UART interface | UART2 configuration |
| LED Indicators | Supply-connected LEDs | Proposed GPIO-controlled indicators |
| Overload Detection | Analog circuit concept | Requires further development |
| Encoder Feedback | Proposed feedback | Future closed-loop control |

Preserving the original schematic demonstrates the engineering design process and distinguishes the manufactured hardware from later design improvements.

---

## 15. Hardware Implementation Status

| Feature | Status |
| :--- | :--- |
| Custom PCB | Manufactured |
| PIC18F57Q43 | Used in prototype |
| L298HN | Not populated |
| FAN8100N | External breadboard implementation |
| ES Motor Gearmotor | Final actuator |
| Motor Direction Control | Firmware developed |
| PWM Control | Firmware developed |
| UART2 Communication | Configured; integration verification required |
| Independent LED Control | Proposed revision |
| Overload Detection | Further development required |
| Closed-Loop Encoder Control | Future improvement |

This distinction ensures that the electrical documentation accurately represents the development of the final prototype.

---

## 16. Engineering Design Resources

| Resource | Download |
| :--- | :--- |
| Final Schematic PDF | [Download PDF](final-schematic.pdf) |
| Final KiCad Design Files | [Download ZIP](final-kicad-project.zip) |
| Previous Schematic PDF | [Download PDF](NEW_Grip_Actuation_Node.pdf) |
| PCB Design PDF | [Download PDF](PCB_Grip_Actuation_Node.pdf) |
| Previous KiCad Design Archive | [Download ZIP](Grip_Actuation_Node_newlayout.zip) |

---

## Conclusion

The schematic design process provided practical experience in electrical circuit development, component integration, power distribution, motor control, and embedded system communication.

The transition from the originally selected L298HN to the external FAN8100N demonstrated the importance of adapting electrical designs to component availability and practical hardware constraints.

Throughout this project, I improved my understanding of KiCad, electrical schematic development, PCB design, hardware troubleshooting, and the relationship between embedded software and electrical hardware.

Future hardware revisions should focus on integrating the motor driver directly into the PCB, improving power efficiency, implementing motor overload protection, developing encoder feedback, and establishing reliable communication between the individual subsystems.
