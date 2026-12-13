# PCB Design


<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
PCB Design & Manufacturing
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Hardware Development
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## Introduction

The printed circuit board (PCB) for the Gripper Actuation Node was designed using KiCad. The purpose of the PCB is to integrate the microcontroller, motor control circuitry, power distribution, protection components, debugging features, and communication interfaces into a single hardware platform.

The PCB was developed to support the electrical and mechanical requirements of Team 104's robotic gripping system.

---

## 1. PCB Design Specifications

| Specification | Description |
| :--- | :--- |
| Design Software | KiCad |
| Subsystem | Gripper Actuation Node |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Original Motor Driver | L298HN |
| Final Motor Driver | FAN8100N |
| Motor Supply Design | 12 V DC |
| Logic Supply Design | 5 V DC |
| Communication | UART2 |
| Motor Control | PWM and Direction Signals |
| PCB Status | Manufactured |

---

## 2. PCB Layout

The PCB layout was developed from the electrical schematic of the Gripper Actuation Node.

Component placement and routing were organized to support power distribution, motor control, communication, and accessibility during hardware testing.

The major considerations during PCB development included:

- Separation of motor power and logic signals.
- Accessible power and communication connectors.
- Appropriate trace routing.
- Component placement and soldering accessibility.
- Ground connections.
- Accessible debugging test points.
- Motor driver integration.
- PCB manufacturing requirements.

### PCB Layout Document

[View PCB Layout PDF](PCB_Grip_Actuation_Node.pdf)

<object data="../PCB_Grip_Actuation_Node.pdf" type="application/pdf" width="100%" height="550">
<p><a href="../PCB_Grip_Actuation_Node.pdf">Open PCB Layout PDF</a></p>
</object>

*Figure 1. PCB layout documentation for the Gripper Actuation Node.*

---

## 3. Electrical Schematic

![Final Electrical Schematic](final-schematic.png)

*Figure 2. Latest electrical schematic revision.*

The electrical schematic establishes the connections between the microcontroller, motor driver, power supply, debugging system, and external connectors.

The latest schematic includes proposed improvements that may differ from the manufactured PCB.

[Download Electrical Schematic PDF](final-schematic.pdf)

---

## 4. Design Rule Check (DRC)

![KiCad Design Rule Check](Garcia_Emmanuel_DRC.png.png)

*Figure 3. Design Rule Check documentation generated during PCB development.*

The Design Rule Check in KiCad was used to evaluate the PCB layout against electrical and manufacturing design constraints.

The DRC process checks for potential issues such as:

- Unconnected electrical nets.
- Insufficient trace clearance.
- Short circuits.
- Incorrect footprint connections.
- Routing violations.
- PCB boundary violations.

This process helps identify potential layout problems before PCB manufacturing.

---

## 5. Design for Manufacturing (DFM)

![Design for Manufacturing Verification](Garcia_Emmanuel_DFM.png.png)

*Figure 4. Design for Manufacturing verification documentation.*

Design for Manufacturing verification was used to evaluate the PCB design against manufacturing requirements.

Manufacturing considerations included:

- Copper trace spacing.
- Minimum trace widths.
- Drill hole dimensions.
- PCB dimensions.
- Component pad geometry.
- Manufacturing file compatibility.

The DFM process provided additional verification before PCB fabrication.

---

## 6. PCB Assembly

After manufacturing, the custom PCB was used as the hardware platform for the Gripper Actuation Node.

The assembly process involved installing electronic components, preparing electrical connections, and integrating the microcontroller with the motor control system.

The hardware development process included:

- Component identification.
- Component placement.
- Soldering.
- Electrical continuity checks.
- Power supply troubleshooting.
- Microcontroller programming.
- External motor driver integration.

---

## 7. Final Hardware Modification

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Motor Driver Design Modification</strong>

<p>
The manufactured PCB was originally designed for the L298HN H-bridge motor driver. Due to component availability and delivery constraints, the FAN8100N was selected as an alternative.
</p>

<p>
The FAN8100N was implemented on an external breadboard and connected to the custom PCB using jumper wires.
</p>

</div>

### External FAN8100N Motor Driver

![FAN8100N Breadboard](fan8100n-breadboard.png)

*Figure 5. External FAN8100N motor driver assembly.*

The external motor driver allowed development of the motor control system to continue without requiring a complete PCB redesign.

### Motor Driver Connections

![Motor Driver Wiring](motor-driver-wiring.png)

*Figure 6. External motor driver connections to the custom PCB.*

The replacement motor driver uses control signals generated by the PIC18F57Q43.

| PIC Pin | Signal | Function |
| :--- | :--- | :--- |
| RA7 | PWM_OUT | Motor duty cycle control |
| RA6 | DIR_1 | Motor direction control |
| RA5 | DIR_2 | Motor direction control |
| RD2 | UART2_TX | Serial transmission |
| RD3 | UART2_RX | Serial reception |
| GND | Ground | Common electrical reference |

The FAN8100N has a different pin configuration from the L298HN and therefore requires separate wiring connections.

---

## 8. Final Prototype

![Final Gripper Actuation Prototype](../static/final-prototype.png)

*Figure 7. Final Gripper Actuation prototype with the custom PCB, external motor driver, and DC gearmotor.*

The final prototype integrates the custom PCB with the PIC18F57Q43 microcontroller, external FAN8100N motor driver, and ES Motor DC gearmotor.

### Final Hardware Components

| Component | Description |
| :--- | :--- |
| Custom PCB | Gripper Actuation Node |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Motor Driver | FAN8100N |
| DC Gearmotor | ES Motor 25SG-370CA-78-EN |
| Rated Motor Voltage | 12 V DC |
| Rated Motor Speed | 108 RPM |
| Encoder | Integrated motor encoder |
| Programming Software | MPLAB X IDE and MCC |

---

## 9. Hardware Testing and Troubleshooting

Hardware testing focused on evaluating the electrical connections, motor control signals, power distribution, and communication interface.

### Motor Control

Firmware was developed to command the following motor operations:

| Operation | Intended Function |
| :--- | :--- |
| Forward | Rotate motor in the forward direction |
| Reverse | Rotate motor in the opposite direction |
| Stop | Disable commanded motor movement |
| PWM Control | Adjust commanded motor duty cycle |

### Electrical Testing

Electrical troubleshooting included investigating:

- 12 V motor supply connections.
- 5 V logic supply connections.
- Common ground connections.
- Motor direction signals.
- PWM output signals.
- UART transmission signals.
- External motor driver wiring.

### Communication Testing

UART2 was configured to communicate motor operating information to the team's Bus Master and User Interface Node.

An oscilloscope was used during investigation of the UART transmission signal.

The presence of electrical activity on the UART output does not independently confirm successful data reception. Additional end-to-end communication verification is required.

---

## 10. Engineering Challenges and Solutions

| Engineering Challenge | Design Response |
| :--- | :--- |
| L298HN component availability | Selected the FAN8100N as an alternative |
| Different motor driver pin configuration | Developed external wiring connections |
| Existing PCB footprint limitations | Implemented the motor driver on a breadboard |
| Motor speed control | Developed PWM-based firmware |
| Motor direction control | Configured independent GPIO outputs |
| UART communication troubleshooting | Investigated transmission signals using an oscilloscope |
| Power distribution troubleshooting | Investigated motor and logic supply connections |

These challenges demonstrated the importance of component availability, electrical compatibility, hardware verification, and flexibility during embedded system development.

---

## 11. PCB Design Improvements

Future PCB revisions could improve the reliability, functionality, and integration of the Gripper Actuation Node.

Recommended improvements include:

- Integrating the selected motor driver directly onto the PCB.
- Eliminating unnecessary external jumper wires.
- Improving motor power distribution.
- Using a more efficient voltage regulator.
- Adding a verified motor current-sensing circuit.
- Implementing motor overload protection.
- Adding independent GPIO-controlled LED indicators.
- Improving UART connector accessibility.
- Adding dedicated UART test points.
- Implementing closed-loop encoder feedback.
- Developing and validating emergency-stop functionality.

These improvements would support a more integrated and reliable hardware design.

---

## 12. Downloadable PCB Design Files

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>Engineering Design Resources</h3>

<p>The following files provide the electrical and PCB design documentation developed throughout the semester.</p>

</div>

| Resource | File Type | Download |
| :--- | :--- | :--- |
| Final Editable KiCad Design Files | ZIP | [Download](final-kicad-project.zip) |
| Previous PCB Design Archive | ZIP | [Download](Grip_Actuation_Node_newlayout.zip) |
| PCB Layout | PDF | [Download](PCB_Grip_Actuation_Node.pdf) |
| Final Electrical Schematic | PDF | [Download](final-schematic.pdf) |
| Previous Electrical Schematic | PDF | [Download](NEW_Grip_Actuation_Node.pdf) |
| Design Rule Check | PNG | [View](Garcia_Emmanuel_DRC.png.png) |
| Manufacturing Verification | PNG | [View](Garcia_Emmanuel_DFM.png.png) |

The final KiCad archive contains the editable schematic and PCB layout files.

---

## Conclusion

The PCB development process provided practical experience in electrical design, component placement, PCB routing, manufacturing verification, soldering, and embedded hardware integration.

The transition from the L298HN to the external FAN8100N demonstrated the importance of adapting engineering designs to component availability and hardware constraints.

Throughout this project, I improved my understanding of KiCad, PCB manufacturing, motor control, electrical troubleshooting, and microcontroller programming.

Future hardware revisions should focus on improving motor driver integration, electrical protection, power efficiency, and communication reliability.
