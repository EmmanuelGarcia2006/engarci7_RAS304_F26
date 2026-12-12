
# Component Selection

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Component Selection & Design Justification
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Final Hardware
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## Introduction

The component selection process for the Gripper Actuation Node focused on electrical compatibility, motor control capabilities, power requirements, communication, component availability, and hardware integration.

Throughout the semester, several components were evaluated to determine their suitability for the robotic gripping system. The original design was modified during hardware development to accommodate component availability and practical implementation requirements.

The final prototype uses a PIC18F57Q43 Curiosity Nano microcontroller, a FAN8100N H-bridge motor driver, and an ES Motor DC gearmotor.

---

## Component Selection Criteria

The following criteria were considered during component selection:

- Operating voltage and current requirements.
- Electrical compatibility.
- Bidirectional motor control.
- PWM motor control capabilities.
- Mechanical actuation requirements.
- Microcontroller compatibility.
- Communication capabilities.
- Component availability and cost.
- PCB integration.
- Ease of programming and troubleshooting.

---

## 1. Microcontroller Selection

### PIC18F57Q43 Curiosity Nano

<p align="center">
  <img src="pic18f57q43.png" width="450" alt="PIC18F57Q43 Curiosity Nano">
</p>

<p align="center">
  <em>Figure 1. PIC18F57Q43 Curiosity Nano development board.</em>
</p>

The PIC18F57Q43 Curiosity Nano was selected as the primary controller for the Gripper Actuation Node.

The microcontroller provides digital inputs and outputs, timers, PWM peripherals, and UART communication capabilities required for embedded motor control and subsystem integration.

### Microcontroller Specifications

| Specification | Description |
| :--- | :--- |
| Manufacturer | Microchip Technology |
| Microcontroller | PIC18F57Q43 |
| Architecture | 8-bit PIC |
| Program Memory | 128 KB Flash |
| Communication | UART, SPI, and I2C |
| Motor Control | GPIO and PWM |
| Programming Language | Embedded C |
| Development Environment | MPLAB X IDE |
| Configuration Software | MCC |

### Selection Justification

The PIC18F57Q43 was selected because it provides the necessary peripherals and GPIO connections for controlling the motor driver and communicating with other embedded systems.

The Curiosity Nano development board also simplifies programming and debugging through its integrated debugger.

The microcontroller is responsible for:

- Generating motor direction signals.
- Generating PWM control signals through the configured GPIO.
- Implementing forward, reverse, and stop operations.
- Controlling motor operation timing.
- Transmitting motor operation information through UART.

[Microchip PIC18F57Q43 Datasheet and Product Information](https://www.microchip.com/en-us/product/PIC18F57Q43)

---

## 2. Motor Driver Selection

The motor driver is responsible for controlling the direction and electrical power delivered to the DC gearmotor.

Several motor driver solutions were considered throughout the development of the Gripper Actuation Node.

### Motor Driver Comparison

| Specification | Cytron MD13S | L298HN | FAN8100N |
| :--- | :--- | :--- | :--- |
| Driver Type | Motor Driver Module | Dual H-Bridge IC | Motor Driver IC |
| Bidirectional Control | Yes | Yes | Yes |
| PWM Control | Yes | Yes | Yes |
| Integration | External Module | Custom PCB | External Breadboard |
| Project Status | Initial Selection | Manufactured PCB Design | Final Prototype |

### Original Selection – Cytron MD13S

The Cytron MD13S was considered during the initial design stage because it provides bidirectional DC motor control and PWM compatibility.

The module provides a convenient motor control solution. However, the project later transitioned toward a motor driver integrated into the custom PCB.

### PCB Selection – L298HN

<p align="center">
  <img src="l298hn.png" width="300" alt="L298HN Motor Driver">
</p>

<p align="center">
  <em>Figure 2. L298HN motor driver selected during PCB development.</em>
</p>

The L298HN was selected during the PCB design stage because it provides H-bridge motor control capabilities and supports bidirectional DC motor operation.

The component was incorporated into the electrical schematic and PCB layout.

However, the L298HN was not available within the required project timeline, preventing its installation in the final prototype.

### Final Selection – FAN8100N

<p align="center">
  <img src="fan8100n.png" width="300" alt="FAN8100N Motor Driver">
</p>

<p align="center">
  <em>Figure 3. FAN8100N motor driver used in the final prototype.</em>
</p>

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Final Hardware Modification</strong>

<p>
Due to the delivery constraints of the L298HN, the FAN8100N was selected as a replacement motor driver. The FAN8100N was installed on an external breadboard and connected to the custom PCB.
</p>

</div>

The FAN8100N was used to support forward, reverse, stop, and PWM-based motor control.

Implementing the replacement motor driver required reviewing component datasheets, identifying electrical connections, and adapting the embedded software.

### Advantages and Limitations

| Advantages | Limitations |
| :--- | :--- |
| Supports bidirectional motor control | Requires external breadboard wiring |
| Supports PWM-based operation | Not integrated directly into the PCB |
| Available during prototype development | Additional electrical connections |
| Allowed hardware development to continue | Less mechanically secure than a soldered PCB |

The replacement motor driver allowed the project to continue despite component availability constraints.

The motor driver's voltage, current, and thermal limitations must be considered when operating the selected gearmotor.

---

## 3. DC Motor Selection

Several actuator alternatives were considered during the initial design process.

The selected motor needed to provide controlled mechanical movement, bidirectional operation, and compatibility with the embedded motor control system.

### Alternative 1 – Hobby 130 DC Motor

<p align="center">
  <img src="Image-Hobby130.png" width="250" alt="Hobby 130 DC Motor">
</p>

<p align="center">
  <em>Figure 4. Hobby 130 DC motor.</em>
</p>

The Hobby 130 DC motor provides a compact and inexpensive actuation solution. However, a basic motor without additional gearing may not provide the controlled speed and torque required for gripping applications.

### Alternative 2 – NEMA 17 Stepper Motor

<p align="center">
  <img src="Image-NEMA17.png" width="250" alt="NEMA 17 Stepper Motor">
</p>

<p align="center">
  <em>Figure 5. NEMA 17 stepper motor.</em>
</p>

The NEMA 17 stepper motor provides controlled incremental movement and positioning capabilities.

However, it requires a different motor driver and control method compared with a brushed DC motor. Its size and integration requirements were also considerations during component selection.

### Alternative 3 – Pololu 25D Gearmotor

<p align="center">
  <img src="Image-Pololu25D.png" width="300" alt="Pololu 25D Gearmotor">
</p>

<p align="center">
  <em>Figure 6. Pololu 25D DC gearmotor.</em>
</p>

The Pololu 25D gearmotor was considered because its geared output provides reduced rotational speed and increased output torque compared with an ungeared motor.

It was selected during the initial design stage before the final actuator was changed.

### Final Selection – ES Motor 25SG-370CA-78-EN

<p align="center">
  <img src="dc-gearmotor.png" width="350" alt="ES Motor DC Gearmotor">
</p>

<p align="center">
  <em>Figure 7. Final ES Motor DC gearmotor with integrated encoder.</em>
</p>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 12px; margin: 20px 0;">

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">12 V</strong><br>
Rated Voltage
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">108 RPM</strong><br>
Rated Speed
</div>

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">DC</strong><br>
Gearmotor
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong style="font-size: 24px;">Encoder</strong><br>
Feedback Capability
</div>

</div>

### Final Motor Specifications

| Specification | Description |
| :--- | :--- |
| Manufacturer | ES Motor |
| Model | 25SG-370CA-78-EN |
| Rated Voltage | 12 V DC |
| Rated Speed | 108 RPM |
| Motor Type | Brushed DC Gearmotor |
| Encoder | Integrated |
| Direction Control | H-Bridge |
| Motor Control | PWM |

### Motor Comparison

| Component | Advantages | Limitations | Selection Status |
| :--- | :--- | :--- | :--- |
| Hobby 130 | Compact and inexpensive | Requires additional gearing for controlled actuation | Alternative |
| NEMA 17 | Incremental position control | Requires a stepper motor driver | Alternative |
| Pololu 25D | Geared mechanical output | Requires compatible motor driver and power supply | Original Selection |
| ES Motor Gearmotor | Geared output and integrated encoder | Requires motor driver and suitable power supply | Final Selection |

### Selection Justification

The ES Motor gearmotor was selected for the final prototype because it was available for hardware development and provided a geared mechanical output suitable for the intended gripping application.

The H-bridge allows the motor to operate in forward and reverse directions, while PWM allows the commanded motor duty cycle to be adjusted.

The integrated encoder provides the capability for future speed and position feedback. Closed-loop encoder control is considered a potential improvement for Hardware V2.0.

---

## 4. Voltage Regulator Selection

### LM7805 Linear Voltage Regulator

<p align="center">
  <img src="lm7805.png" width="250" alt="LM7805 Voltage Regulator">
</p>

<p align="center">
  <em>Figure 8. LM7805 linear voltage regulator.</em>
</p>

The LM7805 was selected in the hardware design to provide a regulated 5 V supply for compatible logic circuitry.

Voltage regulation is necessary because the motor and supporting electronic components require appropriate operating voltages.

| Specification | Description |
| :--- | :--- |
| Component | LM7805 |
| Regulator Type | Linear Voltage Regulator |
| Nominal Output | 5 V DC |
| Application | Logic Power Regulation |

### Selection Justification

The LM7805 provides a straightforward voltage regulation solution with relatively simple supporting circuitry.

A limitation of linear voltage regulators is that excess input voltage is dissipated as heat.

The approximate regulator power dissipation can be calculated using:

**Power Dissipation = (Input Voltage - Output Voltage) × Load Current**

A switching voltage regulator could be considered in Hardware V2.0 to improve efficiency and reduce heat generation.

---

## 5. Additional Component Alternatives

Additional components were considered during the original design process for switching, sensing, and signal conditioning.

### AD8210 Current Sense Amplifier

<p align="center">
  <img src="Image-AD8210.png" width="250" alt="AD8210 Current Sense Amplifier">
</p>

<p align="center">
  <em>Figure 9. AD8210 current sense amplifier.</em>
</p>

The AD8210 is a current sense amplifier that can be used to measure motor current through a current-sensing resistor.

Motor current measurements can support overload detection, motor protection, and monitoring of actuator operating conditions.

### TLV9002 Operational Amplifier

<p align="center">
  <img src="Image-TLV9002.png" width="250" alt="TLV9002 Operational Amplifier">
</p>

<p align="center">
  <em>Figure 10. TLV9002 operational amplifier.</em>
</p>

The TLV9002 is a dual operational amplifier that can support analog signal conditioning and sensor interfacing.

Signal conditioning can improve the usability of analog measurements before processing by the microcontroller.

### BJT Switching Circuit

<p align="center">
  <img src="Image-BJT-Switch.png" width="300" alt="BJT Switching Circuit">
</p>

<p align="center">
  <em>Figure 11. BJT switching circuit considered during component research.</em>
</p>

A bipolar junction transistor switching circuit can be used to control electrical loads through a microcontroller output.

However, a single transistor switching circuit does not independently provide the bidirectional motor control required for opening and closing the gripper.

An H-bridge provides a more suitable architecture for bidirectional DC motor operation.

These components represent additional design considerations and should not be interpreted as verified operational features of the final prototype.

---

## 6. Supporting Electronic Components

Additional components were incorporated into the PCB design to support power distribution, protection, debugging, and electrical connections.

| Component | Reference | Purpose |
| :--- | :--- | :--- |
| Fuse | F1 | Input overcurrent protection |
| Resistors | Various | Current limiting and signal conditioning |
| Capacitors | Various | Filtering and power supply decoupling |
| Red LED | D6 | Motor activity indication |
| Yellow LED | D7 | System status indication |
| Pushbutton | SW1 | Manual debugging input |
| Debounce Capacitor | C8 | Pushbutton signal filtering |
| Ribbon Cable Connector | 8-pin connector | Inter-subsystem connections |
| Power Connector | See schematic | External power connection |
| Test Points | TP | Electrical measurements and troubleshooting |
| GPIO Headers | See schematic | Additional signal connections |

The complete component values, quantities, footprints, and part numbers are documented in the Bill of Materials section.

---

## 7. Final Major Component Selection

| Component | Part Number | Implementation | Purpose |
| :--- | :--- | :--- | :--- |
| Microcontroller | PIC18F57Q43 Curiosity Nano | Custom PCB | Main subsystem controller |
| Original PCB Motor Driver | L298HN | PCB Design | Originally intended motor control |
| Final Motor Driver | FAN8100N | External Breadboard | Bidirectional motor control |
| DC Gearmotor | 25SG-370CA-78-EN | External Actuator | Mechanical actuation |
| Voltage Regulator | LM7805 | PCB Design | Logic voltage regulation |
| Status LEDs | D6 and D7 | PCB Design | Visual debugging |
| Pushbutton | SW1 | PCB Design | Manual debugging |
| Fuse | F1 | PCB Design | Input power protection |
| Communication Interface | UART2 | Microcontroller | Inter-node communication |

---

## 8. MPLAB Code Configurator (MCC)

The PIC18F57Q43 was configured using MPLAB Code Configurator within MPLAB X IDE.

MCC provides a graphical interface for configuring microcontroller peripherals, GPIO connections, communication interfaces, and system settings.

### MCC Application Builder

![MCC Application Builder](mcc-system.png)

*Figure 12. Final MCC Application Builder configuration.*

The Application Builder displays the system modules and configured peripherals used in the embedded software project.

### MCC Pin Grid View

![MCC Pin Grid View](mcc-pins.png)

*Figure 13. Final MCC Pin Grid View showing the microcontroller pin assignments.*

The Pin Grid View identifies the physical microcontroller pins assigned to GPIO and communication functions.

### MCC Pin Configuration Table

![MCC Pin Configuration Table](mcc-pin-config.png)

*Figure 14. Detailed GPIO and UART2 configuration.*

The Pin Configuration Table identifies the direction, assigned function, and configuration of the selected microcontroller pins.

### Final Microcontroller Pin Assignments

| Pin | MCC Location | Assigned Function | Direction |
| :--- | :--- | :--- | :--- |
| RA4 | 25 | Sensor Input | Input |
| RE2 | 29 | Encoder Input | Input |
| RA5 | 26 | DIR_2 | Output |
| RA6 | 33 | DIR_1 | Output |
| RA7 | 32 | PWM Output | Output |
| RD3 | 45 | UART2 RX | Input |
| RD2 | 44 | UART2 TX | Output |

### Motor Control Configuration

The RA5 and RA6 GPIO outputs provide the direction control signals for the FAN8100N motor driver.

RA7 is configured as a digital GPIO output and is assigned to the motor PWM control signal.

The embedded software controls the timing and operating sequence of the motor.

### UART2 Configuration

![MCC UART2 Configuration](mcc-uart.png)

*Figure 15. Final UART2 peripheral configuration.*

UART2 was configured to support communication between the Gripper Actuation Node and the team's Bus Master and User Interface Node.

| UART Connection | Microcontroller Pin | Function |
| :--- | :--- | :--- |
| UART2 TX | RD2 | Transmits motor operation information |
| UART2 RX | RD3 | Receives serial data |
| GND | Common Ground | Shared electrical reference |

The UART transmit interface was developed to communicate motor direction, commanded PWM duty cycle, and motor operating status.

Both communicating microcontrollers must use compatible baud rates and serial communication settings.

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Final Pin Configuration</strong>

<p>
The final motor control configuration uses RA7 for the PWM control signal, RA6 and RA5 for motor direction control, RD2 for UART transmission, and RD3 for UART reception.
</p>

<p>
RA4 and RE2 are configured as sensor and encoder inputs. Their configuration provides support for additional feedback capabilities, but does not independently demonstrate verified feedback operation.
</p>

</div>

---

## 9. Component Selection and Product Requirements

Each major component was selected to support the functional requirements of the robotic gripping system.

| Functional Requirement | Selected Component | Design Justification |
| :--- | :--- | :--- |
| Automated Motor Control | PIC18F57Q43 | Generates motor control signals |
| Bidirectional Movement | FAN8100N | Supports forward and reverse motor operation |
| Adjustable Motor Operation | PWM Control | Adjusts commanded motor duty cycle |
| Mechanical Actuation | ES Motor Gearmotor | Provides geared mechanical movement |
| Logic Power Regulation | LM7805 | Provides regulated logic voltage |
| Subsystem Communication | UART2 | Supports motor status transmission |
| Input Power Protection | Fuse | Provides overcurrent protection when properly rated |
| Hardware Debugging | LEDs and Test Points | Supports electrical troubleshooting |
| Hardware Integration | Custom PCB | Organizes electrical connections |
| Feedback Capability | Integrated Encoder | Supports future closed-loop control |

---

## 10. Design Evolution and Engineering Trade-Offs

The component selection process evolved throughout the semester as hardware availability and implementation requirements changed.

| Design Element | Original Selection | Final Selection |
| :--- | :--- | :--- |
| Microcontroller | PIC18F57Q43 | PIC18F57Q43 |
| Initial Motor Driver | Cytron MD13S | FAN8100N |
| PCB Motor Driver | L298HN | External FAN8100N |
| DC Gearmotor | Pololu 25D | ES Motor 25SG-370CA-78-EN |
| Motor Driver Integration | Integrated PCB Design | External Breadboard |
| Motor Control | Proposed Motor Control | PWM and Direction Control |
| Communication | Proposed Inter-node Communication | UART2 Configuration |

The most significant engineering trade-off was the implementation of an external breadboard motor driver instead of the originally designed PCB motor driver.

Although this modification increased the number of external connections, it allowed hardware development to continue despite component delivery constraints.

Future hardware revisions should prioritize component availability, motor current requirements, electrical compatibility, and direct PCB integration.

---

## 11. Component Resources

The following manufacturer resources provide additional technical information regarding the components considered during development.

| Component | Manufacturer Resource |
| :--- | :--- |
| PIC18F57Q43 | [Microchip Product Information](https://www.microchip.com/en-us/product/PIC18F57Q43) |
| L298HN | [STMicroelectronics L298](https://www.st.com/en/motor-drivers/l298.html) |
| Cytron MD13S | [Cytron Technologies](https://www.cytron.io/) |
| AD8210 | [Analog Devices AD8210](https://www.analog.com/en/products/ad8210.html) |
| TLV9002 | [Texas Instruments TLV9002](https://www.ti.com/product/TLV9002) |
| Pololu Gearmotor | [Pololu Robotics and Electronics](https://www.pololu.com/) |
| LM7805 | [Texas Instruments LM7805](https://www.ti.com/product/LM7805) |

---

## Conclusion

The component selection process provided practical experience in evaluating electronic components, reviewing datasheets, identifying electrical compatibility requirements, and adapting hardware designs to practical constraints.

The final Gripper Actuation Node uses a PIC18F57Q43 microcontroller, FAN8100N motor driver, and ES Motor DC gearmotor to support embedded motor control and mechanical actuation.

The transition from the originally proposed components to the final prototype demonstrates the importance of component availability, electrical compatibility, troubleshooting, and iterative engineering development.



