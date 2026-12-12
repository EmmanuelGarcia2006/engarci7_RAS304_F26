
# Welcome

## RAS 304 – Individual Final Report

**Name:** Emmanuel Garcia  
**Course:** RAS 304 – Fall 2026  
**University:** Arizona State University  
**Team:** 104  
**Subsystem:** Gripper Actuation Node  
**Date:** December 11, 2026  

---

## Introduction

Our team developed a robotic gripping system that integrates embedded hardware, software, motor control, force sensing, and communication between multiple microcontrollers. The purpose of the project is to control the gripping and releasing of objects while allowing the individual subsystems to communicate and operate together.

Throughout the semester, our team applied embedded systems concepts such as microcontroller programming, PCB design, actuator control, electrical interfacing, power management, and serial communication.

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

## Final Hardware Design

The final prototype uses a PIC18F57Q43 Curiosity Nano microcontroller, a FAN8100N H-bridge motor driver, and an ES Motor 12 V DC gearmotor rated at 108 RPM.

The original PCB was designed to use an L298HN H-bridge. However, due to component availability and delivery constraints, the FAN8100N was selected as a replacement. The replacement motor driver was implemented on an external breadboard and connected to the custom PCB.

The microcontroller generates direction and PWM control signals to operate the motor. UART communication was also developed to transmit motor operation information to the team's Bus Master Node.

This design required several hardware and software modifications throughout the semester to accommodate component availability, electrical connections, and system integration.

## Final Prototype

![Final Gripper Actuation Prototype](static/final-prototype.png)

*Figure 1. Final Gripper Actuation prototype, including the custom PCB, external FAN8100N motor driver, and DC gearmotor.*

## Project Learning Outcomes

Throughout this project, I gained practical experience in embedded systems development, PCB manufacturing, soldering, motor control, microcontroller programming, and hardware troubleshooting.

I also learned the importance of verifying component availability, reviewing datasheets, testing electrical connections, and establishing reliable communication between embedded systems before final integration.

## Individual Datasheet

This website documents the design process, component selection, schematic design, PCB development, power requirements, final hardware, and recommendations for future improvements.

## Team Website

[Team 104 Final Project Report](https://ras304-f26-team104.github.io/RAS304-F26-104/  )
