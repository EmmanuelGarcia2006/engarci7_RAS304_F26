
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

## 1. Introduction

The printed circuit board (PCB) for the Gripper Actuation Node was designed using KiCad. The purpose of the PCB is to integrate the microcontroller, motor control circuitry, power distribution, protection components, debugging features, and communication interfaces into a single hardware platform.

The PCB was developed to support the electrical and mechanical requirements of Team 104's robotic gripping system.

---

## 2. PCB Design Specifications

| Specification | Description |
| :--- | :--- |
| Design Software | KiCad |
| Subsystem | Gripper Actuation Node |
| Team | 104 |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Original Motor Driver | L298HN |
| Replacement Motor Driver | FAN8100N |
| Motor Supply Design | 12 V DC |
| Logic Supply Design | 5 V DC |
| Communication Protocol | UART2 |
| Motor Control | Software PWM and Direction Signals |
| PCB Status | Manufactured |
| Programming Software | MPLAB X IDE |
| Programming Language | C |

---

## 3. Manufactured PCB

### Unpopulated PCB – Front View

![Manufactured PCB Front View](manufactured-pcb-front.jpeg)

*Figure 1(a). Front view of the manufactured Team 104 Gripper Actuation Node PCB before component installation.*

### Manufactured PCB – Back View

![Manufactured PCB Back View](manufactured-pcb-back.jpeg)

*Figure 1(b). Back view of the manufactured Team 104 Gripper Actuation Node PCB.*

The front and back photographs document the physical PCB manufactured from the original KiCad design.

The manufactured PCB contains the physical footprints and copper traces developed during the PCB design process.

The board includes footprints for:

- PIC18F57Q43 Curiosity Nano.
- H-bridge motor driver.
- Voltage regulator.
- Power input connector.
- Fuse.
- Resistors and capacitors.
- Debugging LEDs.
- Pushbutton.
- Communication connectors.
- Electrical test points.

The manufactured PCB provided the foundation for component installation, electrical testing, and embedded system integration.

---

## 4. PCB Layout

The PCB layout was developed from the electrical schematic of the Gripper Actuation Node.

Component placement and routing were organized to support power distribution, motor control, communication, and accessibility during hardware testing.

### PCB Design Considerations

- Separation of motor power and logic signals.
- Accessible power and communication connectors.
- Appropriate copper trace routing.
- Component placement and soldering accessibility.
- Common ground connections.
- Accessible debugging test points.
- Motor driver integration.
- PCB manufacturing requirements.

### PCB Layout Document

[View and Download PCB Layout PDF](PCB_Grip_Actuation_Node.pdf)

The downloadable PDF contains the PCB layout documentation developed for the Gripper Actuation Node.

---

## 5. Electrical Schematic

![Final Electrical Schematic](final-schematic.png)

*Figure 2. Latest electrical schematic revision of the Gripper Actuation Node.*

The electrical schematic establishes the connections between the microcontroller, motor driver, power supply, debugging system, and external connectors.

The latest schematic includes design revisions and proposed improvements that may differ from the originally manufactured PCB.

[Download Final Electrical Schematic PDF](final-schematic.pdf)

---

## 6. Design Rule Check (DRC)

![KiCad Design Rule Check](Garcia_Emmanuel_DRC.png.png)

*Figure 3. KiCad Design Rule Check documentation.*

The Design Rule Check was used to evaluate the PCB layout against electrical and manufacturing design constraints.

The DRC process checks for potential issues such as:

- Unconnected electrical nets.
- Insufficient copper trace clearance.
- Short circuits.
- Incorrect footprint connections.
- Routing violations.
- PCB boundary violations.

This process helps identify potential design problems before PCB manufacturing.

---

## 7. Design for Manufacturing (DFM)

![Design for Manufacturing Verification](Garcia_Emmanuel_DFM.png.png)

*Figure 4. Design for Manufacturing verification documentation.*

Design for Manufacturing verification was used to evaluate the PCB design against manufacturing requirements.

Manufacturing considerations included:

- Copper trace spacing.
- Minimum trace widths.
- Drill hole dimensions.
- PCB dimensions.
- Component pad geometry.
- Solder mask clearances.
- Manufacturing file compatibility.

The DFM process provided additional design verification before PCB fabrication.

---

## 8. PCB Assembly

After manufacturing, the custom PCB was used as the hardware platform for the Gripper Actuation Node.

The assembly process involved preparing electrical connections, installing components, and integrating the microcontroller with the motor control system.

The hardware development process included:

1. Component identification.
2. Component placement.
3. Soldering.
4. Electrical continuity checks.
5. Power supply troubleshooting.
6. Microcontroller programming.
7. External motor driver integration.
8. Motor control testing.
9. Team communication development.

---

## 9. Final Hardware Modification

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

*Figure 6. External motor driver wiring connections.*

The replacement motor driver uses control signals generated by the PIC18F57Q43 microcontroller.

The FAN8100N has a different pin configuration from the L298HN and therefore requires separate wiring connections.

---

## 10. Microcontroller Pin Assignments

The following table describes the motor control and communication pins used by the final firmware.

| PIC Pin | Signal | Function |
| :--- | :--- | :--- |
| RA6 | FWD | Forward motor control and software PWM |
| RA5 | REV | Reverse motor control and software PWM |
| RA7 | Unused | Configured as an input in the final firmware |
| RD2 | UART2_TX | Serial data transmission |
| RD3 | UART2_RX | Serial data reception |
| GND | Ground | Common electrical reference |

Software PWM is generated using the RA5 and RA6 motor direction outputs.

UART communication allows the Gripper Actuation Node to exchange information with the Bus Master and User Interface Node.

---

## 11. Final Hardware Components

| Component | Description |
| :--- | :--- |
| Custom PCB | Gripper Actuation Node |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Motor Driver | FAN8100N |
| DC Gearmotor | ES Motor 25SG-370CA-78-EN |
| Rated Motor Voltage | 12 V DC |
| Rated Motor Speed | 108 RPM |
| Encoder | Integrated motor encoder |
| Voltage Regulator Design | LM7805 |
| Communication | UART2 |
| Programming Software | MPLAB X IDE and MCC |

---

## 12. Motor Control Implementation

The firmware was developed to control motor direction, motor stopping, and motor duty cycle.

| Motor Operation | Intended Function |
| :--- | :--- |
| Forward – 100% PWM | Forward rotation at full commanded duty cycle |
| Reverse – 100% PWM | Reverse rotation at full commanded duty cycle |
| Forward – 50% PWM | Forward rotation at reduced duty cycle |
| Reverse – 50% PWM | Reverse rotation at reduced duty cycle |
| Stop | Disable commanded motor movement |
| Emergency Stop | Disable motor control outputs when the stop command is received |

The motor control firmware uses timed forward, reverse, and stop sequences to demonstrate bidirectional motor control.

Actual motor speed depends on mechanical loading, motor characteristics, and the supplied voltage.

---

## 13. Team System Integration

The Gripper Actuation Node was developed to operate alongside the other subsystems of Team 104.

UART communication was implemented to exchange motor operating information with the Bus Master and User Interface Node developed by Sakiya.

The communication system was designed to support:

- Forward motor status.
- Reverse motor status.
- Motor stop status.
- Emergency-stop commands.

The final firmware includes a software emergency-stop function that disables motor control outputs when the designated UART command is received.

This software function is not an independently verified hardware safety system.

Team 104 participated in a live system verification demonstration to present the integration of the individual subsystems.

[View Team 104 Project Website](https://ras304-f26-team104.github.io/RAS304-F26-104/)

---

## 14. Hardware Testing and Verification

Hardware development and troubleshooting focused on evaluating the electrical connections, motor control signals, power distribution, and communication interface.

| Verification Item | Test Objective |
| :--- | :--- |
| Power Input | Verify the required input voltage |
| Voltage Regulation | Verify regulated logic voltage |
| Ground Continuity | Verify common ground connections |
| Microcontroller Programming | Program the PIC18F57Q43 using MPLAB X |
| Forward Motor Control | Demonstrate forward rotation |
| Reverse Motor Control | Demonstrate reverse rotation |
| Motor Stop | Demonstrate motor stopping |
| Software PWM | Evaluate motor duty cycle control |
| UART Communication | Evaluate communication between team nodes |
| Emergency Stop | Evaluate the response to the UART stop command |

The table identifies the verification objectives. It does not represent independently recorded passing results for every test.

---

## 15. Engineering Challenges and Solutions

| Engineering Challenge | Design Response |
| :--- | :--- |
| L298HN component availability | Selected the FAN8100N as an alternative |
| Different motor driver pin configuration | Developed external wiring connections |
| Existing PCB footprint limitations | Implemented the motor driver on a breadboard |
| Motor speed control | Developed software PWM firmware |
| Motor direction control | Configured independent GPIO outputs |
| UART communication troubleshooting | Investigated communication signals and wiring |
| Power distribution troubleshooting | Investigated motor and logic supply connections |
| Emergency-stop communication | Implemented UART-based software stop functionality |

These challenges demonstrated the importance of component availability, electrical compatibility, hardware verification, and flexibility during embedded system development.

---

## 16. Gerber Manufacturing Files

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>PCB Manufacturing Resources</h3>

<p>
The Gerber manufacturing archive contains the fabrication files for the custom Gripper Actuation Node PCB.
</p>

</div>

Gerber manufacturing documentation describes the physical layers and drilling requirements used during PCB fabrication.

The manufacturing archive provides the information needed to reproduce the PCB.

[Download Gerber Manufacturing ZIP](Garcia_Emmanuel_TEAM104GRIP.zip)

---

## 17. PCB Design Improvements

Future PCB revisions could improve the reliability, functionality, and integration of the Gripper Actuation Node.

Recommended improvements include:

- Integrate the selected motor driver directly onto the PCB.
- Eliminate unnecessary external jumper wires.
- Improve motor power distribution.
- Use a more efficient voltage regulator.
- Implement a verified motor current-sensing circuit.
- Implement motor overload protection.
- Improve debugging LED functionality.
- Improve UART connector accessibility.
- Add dedicated UART test points.
- Implement closed-loop encoder feedback.
- Develop and validate independent emergency-stop protection.
- Improve component placement and routing.

These improvements would support a more integrated and reliable hardware design.

---

## 18. Downloadable Engineering Files

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>Complete PCB Design Resources</h3>

<p>
The following files provide the PCB design, manufacturing, electrical schematic, and embedded software documentation developed throughout the semester.
</p>

</div>

| Resource | File Type | Download |
| :--- | :--- | :--- |
| PCB Layout Document | PDF | [Download](PCB_Grip_Actuation_Node.pdf) |
| PCB Design Archive | ZIP | [Download](Grip_Actuation_Node_newlayout.zip) |
| Gerber Manufacturing Files | ZIP | [Download](Garcia_Emmanuel_TEAM104GRIP.zip) |
| Final Electrical Schematic | PDF | [Download](final-schematic.pdf) |
| Final Schematic Image | PNG | [View](final-schematic.png) |
| Design Rule Check | PNG | [View](Garcia_Emmanuel_DRC.png.png) |
| Design for Manufacturing | PNG | [View](Garcia_Emmanuel_DFM.png.png) |
| Manufactured PCB Front | JPEG | [View](manufactured-pcb-front.jpeg) |
| Manufactured PCB Back | JPEG | [View](manufactured-pcb-back.jpeg) |
| FAN8100N Breadboard | PNG | [View](fan8100n-breadboard.png) |
| Motor Driver Wiring | PNG | [View](motor-driver-wiring.png) |
| MPLAB X Project | ZIP | [Download](GRIPPERPROJECT.X.zip) |

---

## Conclusion

The PCB development process provided practical experience in electrical design, component placement, PCB routing, manufacturing verification, soldering, and embedded hardware integration.

The transition from the L298HN to the external FAN8100N demonstrated the importance of adapting engineering designs to component availability and hardware constraints.

Throughout this project, I improved my understanding of KiCad, PCB manufacturing, motor control, electrical troubleshooting, UART communication, and microcontroller programming.

Future hardware revisions should focus on improving motor driver integration, electrical protection, power efficiency, and communication reliability.

---

<div style="background: #8C1D40; color: white; padding: 18px; border-radius: 8px; border-bottom: 4px solid #FFC627; text-align: center;">

<strong>Arizona State University</strong>

<p style="color: #FFC627; margin-bottom: 0;">
RAS 304 | Team 104 | Emmanuel Garcia | Fall 2026
</p>

</div>
