
# Welcome

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Gripper Actuation Node
</h1>

<p style="color: #FFC627; font-size: 18px; margin-top: 10px;">
RAS 304 – Individual Final Report
</p>

<p style="margin-bottom: 0;">
Arizona State University | Team 104 | Fall 2026
</p>

</div>

## RAS 304 – Individual Final Report

| Project Information | Details |
| :--- | :--- |
| **Name** | Emmanuel Garcia |
| **Course** | RAS 304 – Fall 2026 |
| **University** | Arizona State University |
| **Team** | 104 |
| **Subsystem** | Gripper Actuation Node |
| **Date** | December 11, 2026 |

---

## Introduction

Our team developed a robotic gripping system that integrates embedded hardware, software, motor control, force sensing, and communication between multiple microcontrollers. The purpose of the project is to control the gripping and releasing of objects while allowing the individual subsystems to communicate and operate together.

Throughout the semester, our team applied embedded systems concepts such as microcontroller programming, PCB design, actuator control, electrical interfacing, power management, and serial communication.

---

## My Contribution – Gripper Actuation

My primary responsibility was designing and developing the Gripper Actuation Node. This subsystem controls the DC gearmotor responsible for opening and closing the robotic gripper.

My individual responsibilities included:

- Developing the subsystem block diagram.
- Researching and selecting electronic components.
- Designing the schematic and PCB using KiCad.
- Soldering and assembling the PCB.
- Programming the PIC18F57Q43 using MPLAB X IDE and MCC.
- Implementing forward, reverse, and stop motor operations.
- Implementing PWM-based motor control.
- Developing UART communication with the team's Bus Master and User Interface Node.
- Testing and troubleshooting the hardware and software.

---

## Final Hardware Design

The final prototype uses a **PIC18F57Q43 Curiosity Nano microcontroller**, a **FAN8100N H-bridge motor driver**, and an **ES Motor 12 V DC gearmotor rated at 108 RPM**.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 12px; margin: 20px 0;">

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">12 V</strong><br>
Motor Voltage
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">108 RPM</strong><br>
Rated Speed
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

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Hardware Design Modification</strong>

<p>
The original PCB was designed to use an L298HN H-bridge. However, due to component availability and delivery constraints, the FAN8100N was selected as a replacement. The replacement motor driver was implemented on an external breadboard and connected to the custom PCB.
</p>

</div>

The microcontroller generates direction and PWM control signals to operate the motor. UART communication was also developed to transmit motor operation information to the team's Bus Master Node.

This design required several hardware and software modifications throughout the semester to accommodate component availability, electrical connections, and system integration.

---

## Final Prototype

<p align="center">
  <img src="static/final-prototype.png"
       alt="Final Gripper Actuation Prototype"
       style="width: 100%; max-width: 750px; border-radius: 10px; border: 1px solid #999;">
</p>

<p align="center">
  <em>Figure 1. Final Gripper Actuation prototype, including the custom PCB, external FAN8100N motor driver, and DC gearmotor.</em>
</p>

---

## Project Learning Outcomes

Throughout this project, I gained practical experience in embedded systems development, PCB manufacturing, soldering, motor control, microcontroller programming, and hardware troubleshooting.

I also learned the importance of verifying component availability, reviewing datasheets, testing electrical connections, and establishing reliable communication between embedded systems before final integration.

---

## Individual Datasheet

This website documents the design process, component selection, schematic design, PCB development, power requirements, final hardware, and recommendations for future improvements.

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
