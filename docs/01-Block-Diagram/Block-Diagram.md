
# Block Diagram

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Block Diagram & System Architecture
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Final Design
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## Introduction

The Gripper Actuation Node is responsible for controlling the mechanical movement of the robotic gripper. The subsystem integrates a microcontroller, motor driver, DC gearmotor, power regulation circuitry, and communication interfaces.

The purpose of this block diagram is to illustrate the final hardware architecture and explain how electrical power, control signals, communication, and mechanical movement are distributed throughout the subsystem.

The design was updated throughout the semester to accommodate component availability, hardware modifications, software development, and team integration.

---

## Final Block Diagram

![Final Gripper Actuation Block Diagram](final-block-diagram.drawio.png)

*Figure 1. Final block diagram of the Gripper Actuation Node, illustrating power distribution, motor control, UART communication, and mechanical actuation.*

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Final Design Overview</strong>

<p>
The final architecture uses a PIC18F57Q43 Curiosity Nano microcontroller to control a FAN8100N H-bridge motor driver connected to a 12 V DC gearmotor. The subsystem also includes voltage regulation and a UART communication interface with the team's Bus Master and User Interface Node.
</p>

</div>

---

## System Specifications

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 12px; margin: 20px 0;">

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">12 V</strong><br>
Rated Motor Voltage
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">108 RPM</strong><br>
Rated Motor Speed
</div>

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">PWM</strong><br>
Motor Control
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">UART</strong><br>
Communication
</div>

</div>

---

## Hardware Architecture

### 1. DC Power Supply

The DC power supply provides electrical energy to the Gripper Actuation Node. The power is distributed between the motor driver and the voltage regulation circuit.

The selected DC gearmotor is rated for 12 V operation, while the microcontroller and supporting logic circuitry require a lower operating voltage.

The power supply must provide sufficient current to support the motor during normal operation and startup.

### 2. LM7805 Voltage Regulator

The LM7805 voltage regulator is included in the hardware design to provide a regulated 5 V supply for compatible logic circuitry.

Voltage regulation is important because the motor and microcontroller operate at different voltage levels. Providing an appropriate logic supply helps protect electronic components and supports reliable subsystem operation.

### 3. PIC18F57Q43 Curiosity Nano

The PIC18F57Q43 Curiosity Nano serves as the main controller of the Gripper Actuation Node.

The microcontroller was configured using MPLAB Code Configurator (MCC) and programmed in embedded C using MPLAB X IDE.

Its primary responsibilities include:

- Generating PWM control signals.
- Controlling the direction of the DC motor.
- Implementing forward, reverse, and stop operations.
- Managing motor operation timing.
- Transmitting motor operation information through UART.
- Supporting communication with the Bus Master Node.

### 4. FAN8100N H-Bridge Motor Driver

The FAN8100N H-bridge receives control signals from the PIC18F57Q43 and controls the electrical power delivered to the DC motor.

The H-bridge allows the direction of current through the motor to be reversed, supporting both forward and reverse motor operation.

PWM control allows the effective power delivered to the motor to be adjusted, supporting different operating conditions.

The FAN8100N was implemented on an external breadboard and connected to the custom PCB because the originally selected L298HN motor driver was unavailable within the project timeline.

### 5. DC Gearmotor

The final actuator selected for the Gripper Actuation Node is the ES Motor 25SG-370CA-78-EN DC gearmotor.

The motor converts electrical energy into mechanical movement, providing the actuation required to open and close the robotic gripper.

| Motor Specification | Value |
| :--- | :--- |
| Manufacturer | ES Motor |
| Model | 25SG-370CA-78-EN |
| Rated Voltage | 12 V DC |
| Rated Speed | 108 RPM |
| Motor Type | DC Gearmotor |
| Encoder | Integrated |
| Direction Control | H-Bridge |
| Power Control | PWM |

The integrated encoder provides the capability for future speed and position feedback. Closed-loop encoder control is identified as a potential improvement for Hardware V2.0.

### 6. Bus Master and User Interface Node

The Gripper Actuation Node uses UART communication to exchange motor operation information with the Bus Master and User Interface Node developed by Sakiya.

The communication interface was developed to transmit information such as motor direction, commanded PWM duty cycle, and motor operating status.

This interface supports the integration of the individual subsystems and allows the Bus Master Node to monitor actuation information.

### 7. Common Electrical Ground

A common electrical ground provides a shared voltage reference between the microcontroller, motor driver, power supply, and communicating boards.

Establishing a common ground is important for reliable control signals and UART communication.

### 8. Mechanical Gripper Movement

The DC gearmotor provides the mechanical output of the subsystem.

Forward and reverse motor operation supports the intended opening and closing movements of the robotic gripper. The motor driver and microcontroller work together to control the direction and commanded power of the actuator.

---

## Signal and Power Connections

| Source | Destination | Connection | Purpose |
| :--- | :--- | :--- | :--- |
| DC Power Supply | Voltage Regulator | DC Power | Supplies the regulation circuit |
| DC Power Supply | FAN8100N | Motor Supply | Provides motor operating power |
| LM7805 | Logic Circuitry | Regulated Supply | Provides appropriate logic voltage |
| PIC18F57Q43 | FAN8100N | PWM | Adjusts commanded motor power |
| PIC18F57Q43 | FAN8100N | Direction Control | Controls forward and reverse operation |
| FAN8100N | DC Gearmotor | Motor Outputs | Delivers electrical power to the motor |
| PIC18F57Q43 | Bus Master Node | UART TX | Transmits motor operation information |
| Subsystem Electronics | Common Ground | GND | Establishes a shared electrical reference |
| DC Gearmotor | Robotic Gripper | Mechanical Output | Produces gripping and releasing movement |

---

## Product Requirements and Design Justification

Each element of the block diagram was selected to support the functional requirements of the team's robotic gripping system.

| Block Diagram Element | Product Requirement Supported | Design Justification |
| :--- | :--- | :--- |
| DC Power Supply | Sufficient electrical power | Provides energy to operate the motor and supporting circuitry. |
| LM7805 Voltage Regulator | Stable logic voltage | Provides regulated power for compatible electronic components. |
| PIC18F57Q43 | Automated motor control | Executes the embedded software and generates motor control signals. |
| FAN8100N H-Bridge | Bidirectional actuation | Allows the motor to operate in forward and reverse directions. |
| PWM Control | Adjustable actuation | Adjusts commanded motor power for different operating conditions. |
| DC Gearmotor | Mechanical gripping and releasing | Provides the mechanical movement required by the gripper. |
| UART Communication | Subsystem integration | Supports transmission of motor operation information to the Bus Master Node. |
| Common Ground | Reliable electrical communication | Provides a shared voltage reference for control and communication signals. |
| Custom PCB | Hardware integration | Provides organized electrical connections and component mounting. |

The combination of these components supports the team's objective of developing a robotic gripping system with electronically controlled actuation and communication between embedded subsystems.

---

## Original Block Diagram

![Original Gripper Actuation Block Diagram](grip_node_block_diagram.png)

*Figure 2. Original Gripper Actuation block diagram developed during the initial design stage.*

The original block diagram represented the proposed hardware architecture at the beginning of the semester. As the project progressed, several components and implementation decisions were modified to accommodate hardware availability, PCB development, and system integration.

---

## Design Evolution

<div style="border-left: 5px solid #8C1D40; background: rgba(140,29,64,0.06); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>From Initial Concept to Final Prototype</strong>

<p>
The final hardware architecture was developed through an iterative engineering design process. Component availability, electrical compatibility, manufacturing constraints, and hardware testing influenced the transition from the original proposed design to the final prototype.
</p>

</div>

| Design Element | Original Design | Final Design | Reason for Change |
| :--- | :--- | :--- | :--- |
| Motor Driver | Cytron MD13S | FAN8100N | Evolution of the motor driver design and component availability |
| PCB Motor Driver | L298HN | External FAN8100N | L298HN delivery constraints |
| DC Motor | Pololu Gearmotor | ES Motor 25SG-370CA-78-EN | Final actuator selection |
| Hardware Integration | Proposed integrated system | Custom PCB with external breadboard | Adaptation to replacement motor driver |
| Communication | Proposed inter-node communication | UART interface | Integration with the Bus Master Node |
| Motor Control | Proposed actuator control | PWM and direction control | Embedded software development |

### Motor Driver Modification

One of the most significant changes was the replacement of the L298HN motor driver with the FAN8100N.

The L298HN was originally incorporated into the custom PCB design. However, the component was not available within the required project timeline. As a result, the FAN8100N was selected as an alternative and connected externally using a breadboard.

This modification required reviewing component datasheets, adapting electrical connections, and modifying the embedded software.

The experience demonstrated the importance of component availability, hardware compatibility, and flexibility during the engineering design process.

---

## Design Limitations and Future Improvements

Although the final architecture supports motor control development and subsystem integration, several improvements could be implemented in a future hardware revision.

These improvements include:

- Integrating the motor driver directly onto the PCB.
- Reducing external wiring and breadboard connections.
- Implementing closed-loop motor control using encoder feedback.
- Adding motor current monitoring and overload protection.
- Implementing and verifying emergency-stop functionality.
- Improving communication reliability between subsystems.

These potential improvements are discussed further in the Hardware V2.0 section of the individual datasheet.

---

## Block Diagram Source Files

The editable source files for the final block diagram are available below.

[Download Final Block Diagram Source Files (.ZIP)](final-block-diagram.zip)

The source file allows future engineers to review, modify, and expand the hardware architecture.

---

## Conclusion

The final block diagram illustrates how the individual hardware components work together to support the Gripper Actuation Node.

The combination of the PIC18F57Q43 microcontroller, FAN8100N motor driver, DC gearmotor, voltage regulation, and UART communication provides the foundation for electronically controlled gripper movement.

Updating the block diagram throughout the semester helped identify hardware requirements, document design modifications, and improve my understanding of embedded system architecture.

The final design also demonstrates the importance of adapting engineering decisions to practical hardware constraints while maintaining the intended functionality of the subsystem.

---

## Team Website

<p align="center">
  <a href="https://ras304-f26-team104.github.io/RAS304-F26-104/"
     style="display: inline-block; background: #8C1D40; color: white; padding: 12px 25px; border-radius: 6px; text-decoration: none; font-weight: bold;">
    View Team 104 Final Project Report
  </a>
</p>

---

<p align="center">
  <strong>Emmanuel Garcia | Team 104</strong><br>
  RAS 304 – Fall 2026<br>
  Arizona State University
</p>
