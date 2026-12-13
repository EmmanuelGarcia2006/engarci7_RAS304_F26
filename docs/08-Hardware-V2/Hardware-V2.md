
# Hardware V2.0

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Hardware V2.0 – Future Design Improvements
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Engineering Design Evaluation
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## 1. Introduction

Throughout the development of the Gripper Actuation Node, several engineering challenges were encountered involving PCB design, component availability, motor control, power distribution, and communication between subsystems.

The purpose of Hardware V2.0 is to evaluate the original hardware design and identify improvements that would increase the reliability, efficiency, safety, and functionality of the subsystem.

The proposed second version builds upon the experience gained during PCB manufacturing, hardware assembly, microcontroller programming, troubleshooting, and team system verification.

---

## 2. Original Hardware V1.0

![Original Manufactured PCB](../07-PCB-Design/manufactured-pcb-front.jpeg)

*Figure 1. Original manufactured Gripper Actuation Node PCB.*

The original PCB was designed using KiCad and incorporated the PIC18F57Q43 Curiosity Nano microcontroller, motor control circuitry, voltage regulation, protection components, communication connectors, and debugging features.

The original motor driver selected for the PCB was the L298HN. However, due to component availability, the FAN8100N was implemented externally on a breadboard.

Although this modification allowed hardware development to continue, it introduced additional wiring and increased the complexity of the final prototype.

---

## 3. Hardware V1.0 Challenges

| Engineering Challenge | Effect on Hardware V1.0 |
| :--- | :--- |
| L298HN availability | Required an alternative motor driver |
| External FAN8100N | Increased wiring complexity |
| Motor power distribution | Required additional troubleshooting |
| Linear voltage regulation | Reduced theoretical power efficiency |
| UART communication | Required additional integration and debugging |
| Emergency-stop implementation | Relied on software communication |
| Motor current sensing | Required further development |
| External jumper wires | Increased potential connection failures |
| Encoder feedback | Required further firmware development |

These challenges helped identify areas where the hardware could be improved in a future revision.

---

## 4. Proposed Hardware V2.0 Architecture

The proposed second version would integrate the motor driver, microcontroller, power regulation, current sensing, communication, and protection circuitry onto a single PCB.

```mermaid
flowchart TD

    A[12 V DC Power Input] --> B[Fuse and Input Protection]

    B --> C[5 V Buck Converter]
    B --> D[Integrated Motor Driver]

    C --> E[PIC18F57Q43 Microcontroller]
    C --> F[Status LEDs]

    E -->|Direction and PWM| D

    D --> G[DC Gearmotor]

    G -->|Encoder Feedback| E

    D --> H[Current Sensing Circuit]

    H -->|Current Feedback| E

    E <-->|UART Communication| I[Bus Master and UI Node]

    J[Independent Emergency Stop] --> K[Motor Drive Disable]

    K --> D

    E --> F

    classDef maroon fill:#8C1D40,color:#ffffff,stroke:#59112A
    classDef gold fill:#FFC627,color:#222222,stroke:#B88A00

    class A,C,D,E,G,I maroon
    class B,F,H,J,K gold
```

*Figure 2. Proposed Hardware V2.0 system architecture.*

This diagram represents a conceptual future design and has not been manufactured or electrically validated.

---

## 5. Motor Driver Integration

### Hardware V1.0

![External FAN8100N Motor Driver](../07-PCB-Design/fan8100n-breadboard.png)

*Figure 3. External FAN8100N motor driver implementation.*

The original PCB was designed for the L298HN motor driver. Due to component availability, the FAN8100N was implemented on an external breadboard and connected using jumper wires.

### Proposed Hardware V2.0

The second hardware revision would integrate a suitable motor driver directly onto the PCB.

The selected driver would need to satisfy the motor voltage, continuous current, startup current, stall current, and thermal requirements.

The PCB footprint and electrical connections would be developed specifically for the selected motor driver.

### Expected Benefits

- Reduced external wiring.
- Improved electrical reliability.
- Smaller hardware footprint.
- Improved assembly process.
- Easier troubleshooting.
- Reduced potential for loose connections.

---

## 6. Improved Power Regulation

The original electrical design used an LM7805 linear voltage regulator to convert the 12 V input supply into a regulated 5 V output.

A linear regulator dissipates the difference between its input and output voltage primarily as heat.

The approximate theoretical efficiency is:

$$
\eta = \frac{V_{out}}{V_{in}}\times100
$$

$$
\eta = \frac{5}{12}\times100
$$

$$
\eta = 41.67\%
$$

For Hardware V2.0, a switching buck converter could replace the linear voltage regulator.

Assuming a buck converter efficiency of 90%, the theoretical comparison would be:

| Parameter | LM7805 | Proposed Buck Converter |
| :--- | ---: | ---: |
| Input Voltage | 12 V | 12 V |
| Output Voltage | 5 V | 5 V |
| Example Efficiency | 41.67% | 90% |
| Example Output Power | 0.50 W | 0.50 W |
| Calculated Input Power | 1.20 W | 0.56 W |
| Calculated Power Loss | 0.70 W | 0.06 W |

These calculations assume a 100 mA output load and neglect additional losses in the linear regulator. The buck converter efficiency is an illustrative design assumption rather than a measured result.

### Expected Benefits

- Reduced heat generation.
- Improved power efficiency.
- Reduced energy consumption.
- Improved thermal performance.
- Potentially increased battery operating time.

---

## 7. Motor Current Sensing and Overload Protection

The gripper motor may experience increased current consumption when mechanical resistance increases or when the gripper reaches its physical limit.

Hardware V2.0 would incorporate a verified current-sensing circuit to monitor motor current.

A proposed implementation would include:

- A current-sense resistor.
- A suitable current-sense amplifier.
- Signal filtering.
- An analog input to the microcontroller.
- A calibrated current threshold.
- Firmware-based overload detection.

The voltage across a current-sense resistor can be calculated using Ohm's law:

$$
V_{sense} = I_{motor}R_{sense}
$$

The resistor power dissipation can be calculated using:

$$
P_{sense} = I_{motor}^{2}R_{sense}
$$

The resistor and amplifier would be selected after verifying the motor's operating and stall current requirements.

If excessive current is detected, the firmware could disable commanded motor movement and report an overload condition to the user interface.

This improvement could help protect the motor, motor driver, and mechanical gripper assembly.

---

## 8. Improved Emergency-Stop Functionality

The final microcontroller firmware includes a UART-based software emergency-stop function.

The Gripper Actuation Node is designed to receive an emergency-stop command from Sakiya's Bus Master and User Interface Node.

When the designated command is received, the firmware disables the motor control outputs.

However, relying entirely on software communication introduces potential limitations if communication is interrupted or the microcontroller becomes unresponsive.

Hardware V2.0 would investigate an independent emergency-stop circuit that disables motor drive without relying exclusively on UART communication.

### Proposed Improvements

- Independent hardware motor-drive disable.
- Software emergency-stop command.
- Communication timeout detection.
- Safe startup conditions.
- Latched stop state.
- Controlled manual reset.
- Emergency-stop status indication.

The proposed emergency-stop system would require electrical validation and testing before being considered a reliable safety function.

---

## 9. Improved Encoder Feedback

The ES Motor 25SG-370CA-78-EN DC gearmotor includes an integrated encoder.

Hardware V2.0 would improve the use of encoder feedback to monitor motor movement.

Potential applications include:

- Motor speed measurement.
- Motor direction verification.
- Position estimation.
- Detection of unexpected motor stopping.
- Closed-loop speed control.
- Improved gripper movement consistency.

Closed-loop control would allow the microcontroller to adjust the commanded PWM duty cycle based on measured motor behavior.

This would provide more consistent motor operation compared with relying exclusively on timed motor commands.

---

## 10. Improved Debugging and Status Indicators

Hardware V2.0 would incorporate dedicated LED indicators to provide information about the operating condition of the subsystem.

| LED Color | Proposed Function |
| :--- | :--- |
| Green | Power supply available |
| Red | Motor activity |
| Yellow | Motor overload or system fault |

The status indicators would provide visual feedback during hardware testing, system integration, and troubleshooting.

Dedicated test points would also be included for:

- 12 V power input.
- Regulated 5 V supply.
- Ground.
- Motor direction signals.
- PWM control signals.
- UART transmission.
- UART reception.
- Current-sensing output.
- Encoder feedback.

These improvements would make electrical verification easier using a multimeter or oscilloscope.

---

## 11. Improved UART Communication

Hardware V2.0 would improve communication reliability between the Gripper Actuation Node and the other subsystems of Team 104.

The communication system would continue to use UART for exchanging motor status and control information.

Proposed improvements include:

- Clearly defined communication messages.
- Communication timeout detection.
- Error detection.
- Improved connector labeling.
- Consistent connector pin assignments.
- Dedicated UART test points.
- Defined startup and fault states.

These improvements would help the system respond predictably to communication interruptions and unexpected operating conditions.

---

## 12. PCB Layout Improvements

The second PCB revision would incorporate improvements based on the experience gained during the manufacturing and assembly of Hardware V1.0.

### Proposed PCB Changes

- Integrate the selected motor driver directly onto the PCB.
- Reduce unnecessary external jumper wires.
- Improve high-current power trace routing.
- Verify trace widths against expected current.
- Improve ground return paths.
- Place decoupling capacitors near relevant power pins.
- Improve component placement.
- Improve connector accessibility.
- Add clearly labeled test points.
- Verify all component footprints before manufacturing.
- Perform updated DRC and DFM verification.

The revised PCB would be designed to improve electrical performance, manufacturing quality, and assembly accessibility.

---

## 13. Hardware V1.0 vs. Hardware V2.0

| Design Feature | Hardware V1.0 | Proposed Hardware V2.0 |
| :--- | :--- | :--- |
| Microcontroller | PIC18F57Q43 | PIC18F57Q43 |
| Motor Driver | External FAN8100N | Integrated compatible motor driver |
| Voltage Regulation | LM7805 design | Switching buck converter |
| Motor Control | Software PWM | Hardware PWM where appropriate |
| Motor Feedback | Encoder-equipped motor | Closed-loop encoder feedback |
| Current Sensing | Further development required | Verified current-sensing circuit |
| Overload Protection | Further development required | Current-based protection |
| Emergency Stop | UART software command | Hardware and software protection |
| Communication | UART | UART with fault handling |
| Debugging | Existing test points and indicators | Expanded debugging features |
| Wiring | External jumper wires | Integrated PCB connections |
| PCB Status | Manufactured | Proposed future revision |

---

## 14. Proposed Hardware V2.0 Verification Plan

Before manufacturing and implementing Hardware V2.0, the updated design would require additional verification.

| Verification Test | Expected Result |
| :--- | :--- |
| Power Input Test | Correct input voltage |
| Voltage Regulation Test | Stable regulated 5 V output |
| Current Consumption Test | Current within component ratings |
| Forward Motor Test | Correct forward rotation |
| Reverse Motor Test | Correct reverse rotation |
| PWM Test | Adjustable motor duty cycle |
| Encoder Test | Accurate motor feedback |
| Overload Test | Motor drive disabled at validated threshold |
| Emergency-Stop Test | Motor drive disabled safely |
| Communication Test | Reliable exchange of UART messages |
| Thermal Test | Components remain within rated temperatures |
| DRC Verification | Design rule violations resolved |
| DFM Verification | Manufacturing requirements satisfied |

These tests represent the proposed verification plan for the second hardware revision and have not yet been performed.

---

## 15. Engineering Lessons Learned

Throughout the development of the Gripper Actuation Node, I gained practical experience in designing, manufacturing, assembling, programming, and troubleshooting embedded hardware.

One of the most important lessons I learned was the importance of verifying component availability and electrical compatibility before manufacturing a PCB.

I also learned that hardware design requires careful consideration of power consumption, communication reliability, motor control, component placement, and electrical protection.

The challenges encountered during the project helped me develop stronger problem-solving skills and a better understanding of the relationship between electrical hardware and embedded software.

These experiences will help me improve future robotics and embedded system designs.

---

## 16. Supporting Engineering Documentation

| Resource | Link |
| :--- | :--- |
| Original Electrical Schematic | [View Schematic](../04-Schematic/schematic.md) |
| PCB Design and Manufacturing | [View PCB Design](../07-PCB-Design/PCB-Design.md) |
| Power Budget | [View Power Budget](../05-Power-Budget/Power-Budget.md) |
| Microcontroller Firmware | [View Microcontroller Code](../06-Microcontroller-Code/Microcontroller-Code.md) |
| Final Schematic PDF | [Download PDF](../07-PCB-Design/final-schematic.pdf) |
| Original PCB Layout | [Download PDF](../07-PCB-Design/PCB_Grip_Actuation_Node.pdf) |
| Gerber Manufacturing Files | [Download ZIP](../07-PCB-Design/Garcia_Emmanuel_TEAM104GRIP.zip) |
| MPLAB X Project | [Download ZIP](../06-Microcontroller-Code/GRIPPERPROJECT.X.zip) |

---

## Conclusion

Hardware V2.0 represents a proposed improvement to the original Gripper Actuation Node developed throughout RAS 304.

The proposed improvements focus on motor driver integration, power efficiency, motor feedback, electrical protection, communication reliability, and PCB layout optimization.

Developing Hardware V1.0 provided valuable experience in applying engineering principles to a physical embedded system.

The lessons learned from this project would support the development of a more reliable, efficient, and integrated robotic gripper control system in a future hardware revision.

---

<div style="background: #8C1D40; color: white; padding: 18px; border-radius: 8px; border-bottom: 4px solid #FFC627; text-align: center;">

<strong>Arizona State University</strong>

<p style="color: #FFC627; margin-bottom: 0;">
RAS 304 | Team 104 | Emmanuel Garcia | Fall 2026
</p>

</div>
