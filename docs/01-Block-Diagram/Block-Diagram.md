
---

## Final System Architecture

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 20px; border-radius: 8px; border-bottom: 5px solid #FFC627; color: white;">

<h2 style="color: white; margin: 0;">
Final Gripper Actuation Node Architecture
</h2>

<p style="color: #FFC627;">
Team 104 | RAS 304 – Fall 2026
</p>

</div>

### Original Block Diagram

![Original Block Diagram](grip_node_block_diagram.png)

*Original system architecture developed during the initial design phase.*

### Revised Block Diagram

![Revised Block Diagram](final-block-diagram.drawio.png)

*Revised system architecture developed during hardware development.*

### Final Block Diagram

![Final System Architecture](final-block-diagram.drawio%20%281%29.png)

*Final system architecture of the Gripper Actuation Node, including power distribution, motor control, UART communication, and emergency-stop functionality.*

The final block diagram represents the updated hardware architecture developed throughout the semester. The system integrates the PIC18F57Q43 microcontroller, FAN8100N motor driver, 12 V DC gearmotor, voltage regulation circuitry, and communication with Sakiya's subsystem.

---

## System Architecture and Product Requirements

Each element of the final block diagram contributes to meeting the functional requirements of the Gripper Actuation Node.

| System Element | Function | Product Requirement Supported |
| :--- | :--- | :--- |
| 12 V Power Supply | Provides electrical power | Supply sufficient power to the motor and control circuitry |
| Fuse | Provides overcurrent protection | Improve electrical protection |
| Voltage Regulator | Converts the input voltage to the required logic voltage | Provide appropriate voltage for the control electronics |
| PIC18F57Q43 | Executes embedded control firmware | Control motor operation and subsystem communication |
| RA5 and RA6 | Generate direction and software PWM signals | Support bidirectional motor operation and duty cycle control |
| FAN8100N | Controls electrical power delivered to the motor | Enable forward, reverse, and stop operations |
| 12 V DC Gearmotor | Produces mechanical motion | Provide actuation for the gripping mechanism |
| UART | Transfers commands and operating information | Support communication between team subsystems |
| Sakiya's Board | Exchanges motor status and stop commands | Support coordinated subsystem operation |
| Emergency Stop Button | Initiates an emergency-stop command | Provide a method for requesting motor shutdown |

---

## Power Distribution

The system was designed to operate from a 12 V DC power supply. The input power passes through a fuse before being distributed to the motor driver and voltage regulation circuitry.

The FAN8100N receives the motor supply voltage, while the voltage regulator provides the intended logic supply voltage for the control electronics.

Separating the motor supply from the regulated logic supply helps accommodate the different voltage requirements of the system components.

---

## Motor Control Architecture

The PIC18F57Q43 microcontroller generates motor control signals using the RA5 and RA6 GPIO pins.

These signals are transmitted to the FAN8100N motor driver, which controls the direction and operation of the 12 V DC gearmotor.

The firmware was developed to support:

- Forward motor operation.
- Reverse motor operation.
- Motor stopping.
- Software PWM duty cycle control.
- Communication of motor operating status.
- Software emergency-stop functionality.

The FAN8100N was implemented externally on a breadboard because the originally selected L298HN motor driver was unavailable within the project timeline.

---

## Communication Architecture

UART communication was implemented to exchange information between the Gripper Actuation Node and Sakiya's subsystem.

| Signal | PIC18F57Q43 Pin | Purpose |
| :--- | :--- | :--- |
| UART2 TX | RD2 | Transmit motor operating status |
| UART2 RX | RD3 | Receive commands from the external subsystem |
| GND | Ground | Provide a common electrical reference |
| Forward Control | RA6 | Control forward motor operation |
| Reverse Control | RA5 | Control reverse motor operation |

The communication interface was designed to transmit motor operating information, including forward, reverse, and stop states.

The UART interface also supports receiving the designated emergency-stop command from the external subsystem.

---

## Emergency Stop Architecture

The emergency-stop button is connected to Sakiya's subsystem.

When the emergency-stop button is pressed, the external subsystem is intended to transmit an emergency-stop command through UART to the Gripper Actuation Node.

The final firmware is designed to disable the motor control outputs and latch the software emergency-stop condition until the microcontroller is reset.

### Emergency Stop Signal Flow

```mermaid
flowchart TD
    A[Emergency Stop Button] --> B[Sakiya's Board]
    B --> C[UART Communication]
    C --> D[PIC18F57Q43]
    D --> E[Disable RA5 and RA6 Motor Commands]
    E --> F[FAN8100N Motor Driver]
    F --> G[Motor Drive Disabled]

    style A fill:#D32F2F,color:#FFFFFF
    style B fill:#E1D5F5,color:#222222
    style C fill:#DCEBFA,color:#222222
    style D fill:#8C1D40,color:#FFFFFF
    style E fill:#FFC627,color:#222222
    style F fill:#C8E6C9,color:#222222
    style G fill:#D32F2F,color:#FFFFFF
```

This architecture represents the intended software emergency-stop functionality. It does not constitute an independently verified hardware emergency-stop safety circuit.

---

## Design Evolution

The Gripper Actuation Node architecture evolved throughout the semester as component availability, hardware requirements, and team integration requirements changed.

| Design Area | Final Design Decision | Reason for Change |
| :--- | :--- | :--- |
| Motor Driver | FAN8100N | Alternative selected because of L298HN availability constraints |
| Motor | ES Motor 25SG-370CA-78-EN | Selected for the final motor configuration |
| Power Supply | 12 V DC | Match the motor's rated operating voltage |
| Motor Driver Integration | External breadboard | Accommodate the replacement motor driver without manufacturing a new PCB |
| Motor Control | RA5 and RA6 | Support direction control and software PWM |
| Communication | UART2 | Exchange operating information between team subsystems |
| Emergency Stop | UART-based software command | Support coordinated motor shutdown requests |

These design changes demonstrate the importance of adapting engineering solutions to practical hardware limitations, component availability, and system integration requirements.

---

## Block Diagram Color Legend

| Color | System Category |
| :--- | :--- |
| 🟨 Gold | Power supply and protection |
| 🟧 Orange | Voltage regulation |
| Maroon | Microcontroller |
| 🟦 Blue | Control and communication signals |
| 🟩 Green | Motor actuation |
| 🟥 Red | Emergency-stop functionality |
| 🟪 Purple | External subsystem |

---

## Downloadable Block Diagram Resources

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>Block Diagram Engineering Files</h3>

<p>
The following resources document the evolution of the Gripper Actuation Node architecture from the original design to the final system configuration.
</p>

</div>

| Resource | File Type | Download |
| :--- | :--- | :--- |
| Original Block Diagram | PNG | [View](grip_node_block_diagram.png) |
| Revised Block Diagram | PNG | [View](final-block-diagram.drawio.png) |
| Revised Block Diagram Source | ZIP | [Download](final-block-diagram.zip) |
| Final System Architecture | PNG | [View](final-block-diagram.drawio%20%281%29.png) |
| Final System Architecture Source | ZIP | [Download](final-block-diagram%20%281%29.zip) |

---

## Conclusion

The final block diagram documents the electrical architecture, motor control system, power distribution, and communication interfaces of the Gripper Actuation Node.

Throughout the semester, the system architecture was modified to accommodate component availability, hardware development challenges, and team communication requirements.

This process improved my understanding of embedded system architecture, electrical integration, motor control, power distribution, and engineering design decisions.

---

<div style="background: #8C1D40; color: white; padding: 18px; border-radius: 8px; border-bottom: 4px solid #FFC627; text-align: center;">

<strong>Arizona State University</strong>

<p style="color: #FFC627; margin-bottom: 0;">
RAS 304 | Team 104 | Emmanuel Garcia | Fall 2026
</p>

</div>


---

