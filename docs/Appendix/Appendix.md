
# Appendix & Resources

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Appendix & Engineering Resources
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Final Project Documentation
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## 1. Introduction

This appendix provides supporting engineering documentation, hardware design files, manufacturing resources, embedded software, and technical references associated with the development of the Gripper Actuation Node.

These resources document the engineering design process and provide information that can support future development, troubleshooting, manufacturing, and modification of the subsystem.

---

## 2. Project Information

| Project Information | Description |
| :--- | :--- |
| University | Arizona State University |
| Course | RAS 304 |
| Semester | Fall 2026 |
| Student | Emmanuel Garcia |
| Team | 104 |
| Subsystem | Gripper Actuation Node |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Original Motor Driver | L298HN |
| Replacement Motor Driver | FAN8100N |
| Motor | ES Motor 25SG-370CA-78-EN |
| Motor Voltage | 12 V DC |
| Rated Motor Speed | 108 RPM |
| Communication Protocol | UART |
| PCB Design Software | KiCad |
| Programming Software | MPLAB X IDE |
| Programming Language | C |

---

## 3. Final Report Navigation

The following pages document the engineering development process for the Gripper Actuation Node.

| Section | Description | Link |
| :--- | :--- | :--- |
| Welcome | Project overview and individual responsibilities | [View Page](../index.md) |
| 01 Block Diagram | Subsystem architecture and connections | [View Page](../01-Block-Diagram/Block-Diagram.md) |
| 02 Component Selection | Component evaluation and selection | [View Page](../02-Component-Selection/Component-Selection.md) |
| 03 BOM | Bill of materials and component costs | [View Page](../03-BOM/BOM.md) |
| 04 Schematic | Electrical circuit design | [View Page](../04-Schematic/schematic.md) |
| 05 Power Budget | Electrical power requirements and calculations | [View Page](../05-Power-Budget/Power-Budget.md) |
| 06 Microcontroller Code | Embedded software and motor control | [View Page](../06-Microcontroller-Code/Microcontroller-Code.md) |
| 07 PCB Design | PCB layout, manufacturing, and hardware development | [View Page](../07-PCB-Design/PCB-Design.md) |
| 08 Hardware V2.0 | Proposed future hardware improvements | [View Page](../08-Hardware-V2/Hardware-V2.md) |

---

## 4. Manufactured Hardware

### Gripper Actuation Node PCB

![Manufactured PCB](../07-PCB-Design/manufactured-pcb-front.jpeg)

*Figure 1. Manufactured Gripper Actuation Node PCB before component installation.*

The custom PCB was designed to integrate the microcontroller, motor control circuitry, power distribution, protection components, communication interfaces, and debugging features.

### External Motor Driver

![External FAN8100N](../07-PCB-Design/fan8100n-breadboard.png)

*Figure 2. External FAN8100N motor driver implementation.*

The FAN8100N was selected as a replacement for the originally planned L298HN motor driver due to component availability.

### Motor Driver Wiring

![Motor Driver Wiring](../07-PCB-Design/motor-driver-wiring.png)

*Figure 3. External motor driver wiring documentation.*

The replacement motor driver was connected to the custom PCB using external wiring.

---

## 5. Electrical Schematic Resources

![Final Electrical Schematic](../07-PCB-Design/final-schematic.png)

*Figure 4. Latest electrical schematic revision.*

The electrical schematic documents the connections between the microcontroller, motor driver, voltage regulation circuitry, protection components, and communication interfaces.

The latest schematic includes revisions and proposed improvements that may differ from the originally manufactured PCB.

| Resource | File Type | Download |
| :--- | :--- | :--- |
| Final Electrical Schematic | PDF | [Download](../07-PCB-Design/final-schematic.pdf) |
| Final Electrical Schematic Image | PNG | [View](../07-PCB-Design/final-schematic.png) |
| Editable KiCad Design Files | ZIP | [Download](../04-Schematic/final-kicad-project.zip) |
| Original Schematic Documentation | PDF | [Download](../04-Schematic/NEW_Grip_Actuation_Node.pdf) |

---

## 6. PCB Design and Manufacturing Resources

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>PCB Engineering Files</h3>

<p>
These files contain PCB layout documentation, editable design resources, manufacturing information, and design verification documentation.
</p>

</div>

| Resource | File Type | Download |
| :--- | :--- | :--- |
| PCB Layout Document | PDF | [Download](../07-PCB-Design/PCB_Grip_Actuation_Node.pdf) |
| PCB Design Archive | ZIP | [Download](../07-PCB-Design/Grip_Actuation_Node_newlayout.zip) |
| Gerber Manufacturing Files | ZIP | [Download](../07-PCB-Design/Garcia_Emmanuel_TEAM104GRIP.zip) |
| Manufactured PCB Photograph | JPEG | [View](../07-PCB-Design/manufactured-pcb-front.jpeg) |
| Design Rule Check | PNG | [View](../07-PCB-Design/Garcia_Emmanuel_DRC.png.png) |
| Design for Manufacturing | PNG | [View](../07-PCB-Design/Garcia_Emmanuel_DFM.png.png) |

### Design Rule Check

![Design Rule Check](../07-PCB-Design/Garcia_Emmanuel_DRC.png.png)

*Figure 5. PCB Design Rule Check documentation.*

### Design for Manufacturing

![Design for Manufacturing](../07-PCB-Design/Garcia_Emmanuel_DFM.png.png)

*Figure 6. PCB Design for Manufacturing documentation.*

---

## 7. Embedded Software Resources

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>Complete MPLAB X Project</h3>

<p>
The Gripper Actuation Node firmware was developed using MPLAB X IDE, MPLAB Code Configurator, and the XC8 C compiler.
</p>

</div>

The firmware was developed to support:

- Forward motor rotation.
- Reverse motor rotation.
- Motor stopping.
- 100% commanded motor duty cycle.
- 50% commanded motor duty cycle.
- Software PWM.
- UART communication.
- Software emergency-stop functionality.

### Download Source Code

[Download Complete MPLAB X Project ZIP](../06-Microcontroller-Code/GRIPPERPROJECT.X.zip)

[View Complete Microcontroller Source Code](../06-Microcontroller-Code/Microcontroller-Code.md)

### Microcontroller Pin Reference

| PIC Pin | Function |
| :--- | :--- |
| RA6 | Forward motor control and software PWM |
| RA5 | Reverse motor control and software PWM |
| RA7 | Unused input in the final firmware |
| RD2 | UART2 transmission |
| RD3 | UART2 reception |
| GND | Common electrical reference |

The firmware includes a software emergency-stop function that disables the motor control outputs when the designated UART command is received.

This function is not an independently validated hardware safety system.

---

## 8. Power Budget Resources

The power budget documents the electrical requirements of the Gripper Actuation Node, including voltage requirements, estimated current consumption, and power supply considerations.

| Resource | Link |
| :--- | :--- |
| Power Budget Report | [View Page](../05-Power-Budget/Power-Budget.md) |
| Original Power Budget Calculations | [Download PDF](../05-Power-Budget/Power-Budget_in.pdf) |
| Power Budget Supporting Image 1 | [View](../05-Power-Budget/Image1.png) |
| Power Budget Supporting Image 2 | [View](../05-Power-Budget/Image2.png) |

The original calculations should be considered design estimates and may require revision based on measured current consumption and the replacement motor driver.

---

## 9. Component Technical References

The following technical references provide information about the components associated with the Gripper Actuation Node.

| Component | Technical Reference |
| :--- | :--- |
| PIC18F57Q43 Microcontroller | [Microchip Product Information](https://www.microchip.com/en-us/product/PIC18F57Q43) |
| PIC18F57Q43 Curiosity Nano | [Microchip Development Boards](https://www.microchip.com/) |
| L298HN Motor Driver | [STMicroelectronics L298 Datasheet](https://www.st.com/resource/en/datasheet/l298.pdf) |
| FAN8100N Motor Driver | [onsemi Manufacturer Website](https://www.onsemi.com/) |
| LM7805 Voltage Regulator | [Texas Instruments LM7800 Product Information](https://www.ti.com/product/LM7800) |
| MCP6001 Operational Amplifier | [Microchip Product Information](https://www.microchip.com/en-us/product/MCP6001) |
| ES Motor 25SG-370CA-78-EN | 12 V DC gearmotor with integrated encoder |

The L298HN was the original motor driver selection, while the FAN8100N was used as the external replacement.

The MCP6001 was associated with the current-sensing circuit design, which requires further development and verification.

---

## 10. Engineering Software and Development Tools

| Software | Purpose | Resource |
| :--- | :--- | :--- |
| KiCad | Electrical schematic and PCB design | [Official Website](https://www.kicad.org/) |
| MPLAB X IDE | Embedded software development | [Official Website](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide) |
| MPLAB Code Configurator | Microcontroller peripheral configuration | [Microchip MCC](https://www.microchip.com/en-us/tools-resources/configure/mplab-code-configurator) |
| XC8 Compiler | Embedded C compilation | [Microchip Development Tools](https://www.microchip.com/) |
| GitHub | Project documentation and version control | [GitHub](https://github.com/) |
| MkDocs | Engineering documentation website | [MkDocs](https://www.mkdocs.org/) |
| Material for MkDocs | Website formatting and navigation | [Material Documentation](https://squidfunk.github.io/mkdocs-material/) |
| Mermaid | System architecture diagrams | [Mermaid Documentation](https://mermaid.js.org/) |

---

## 11. Team 104 Project Resources

The Gripper Actuation Node was developed as an individual subsystem within the larger Team 104 robotic system.

Team integration involved the development of communication between individual microcontrollers and the coordination of sensing, actuation, and user interface functionality.

<div style="background: rgba(140,29,64,0.08); border-left: 5px solid #8C1D40; padding: 20px; border-radius: 5px;">

<h3>Team 104 Project Website</h3>

<p>
The team website provides documentation of the overall robotic system, team responsibilities, system architecture, connection tables, and software integration.
</p>

</div>

[View Team 104 Website](https://ras304-f26-team104.github.io/RAS304-F26-104/)

### Individual Project Repository

[View Individual GitHub Repository](https://github.com/EmmanuelGarcia2006/engarci7_RAS304_F26)

### Individual Final Report

[View Individual Project Website](https://emmanuelgarcia2006.github.io/engarci7_RAS304_F26/)

---

## 12. Hardware Verification Documentation

The hardware verification process focused on demonstrating the functionality of the Gripper Actuation Node and its interaction with the other team subsystems.

| Verification Area | Documentation |
| :--- | :--- |
| Electrical Design | Schematic and PCB documentation |
| PCB Manufacturing | Manufactured PCB photograph and Gerber files |
| Design Verification | DRC and DFM documentation |
| Microcontroller Programming | MPLAB X project and C source code |
| Motor Control | Firmware and motor driver documentation |
| Power Distribution | Power budget and schematic |
| Team Communication | UART firmware and team documentation |
| Emergency Stop | Software implementation |
| Future Improvements | Hardware V2.0 report |

Team 104 participated in a live system verification demonstration.

The documentation provided in this appendix supports the verification process but does not independently establish that every individual hardware test passed.

---

## 13. Design Limitations and Future Development

The following areas were identified for further engineering development:

- Direct integration of the replacement motor driver onto the PCB.
- Improved power regulation and electrical efficiency.
- Verified motor current sensing.
- Motor overload protection.
- Closed-loop encoder feedback.
- Improved UART communication reliability.
- Independent emergency-stop protection.
- Improved component placement and PCB routing.

Additional information regarding these proposed improvements is available on the Hardware V2.0 page.

[View Hardware V2.0](../08-Hardware-V2/Hardware-V2.md)

---

## 14. Acknowledgments

I would like to acknowledge the RAS 304 teaching team and my Team 104 teammates for their assistance, feedback, and collaboration throughout the development of the Gripper Actuation Node.

This project provided valuable experience in electrical engineering, PCB design, embedded programming, hardware manufacturing, troubleshooting, and robotic system integration.

---

## 15. Final Project Reflection

Throughout this semester, I developed a stronger understanding of the relationship between electrical hardware and embedded software.

Designing my own PCB, selecting components, developing microcontroller firmware, and integrating my subsystem with other team members allowed me to apply engineering concepts to a physical robotic system.

The challenges I encountered with motor driver availability, power distribution, and UART communication helped me improve my troubleshooting and problem-solving skills.

This experience will support my future development as a robotics and autonomous systems engineer.

---

<div style="background: #8C1D40; color: white; padding: 25px; border-radius: 8px; border-bottom: 5px solid #FFC627; text-align: center;">

<h2 style="color: white; margin-top: 0;">
Arizona State University
</h2>

<p style="color: #FFC627;">
Robotics and Autonomous Systems
</p>

<p>
Emmanuel Garcia | Team 104
</p>

<p>
RAS 304 – Fall 2026
</p>

<p style="margin-bottom: 0;">
Gripper Actuation Node – Final Engineering Report
</p>

</div>
