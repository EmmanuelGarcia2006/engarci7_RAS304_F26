
# Power Budget

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Power Budget & Distribution
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Electrical Power Analysis
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## 1. Introduction

The purpose of the power budget is to determine the electrical power requirements of the Gripper Actuation Node and evaluate the power distribution system.

The system was designed to use a 12 V DC power supply for motor actuation and a regulated 5 V supply for the control circuitry.

The power budget considers the operating voltage, current consumption, voltage regulation, power dissipation, and electrical protection requirements of the subsystem.

---

## 2. Power Distribution

The Gripper Actuation Node uses two primary voltage levels.

| Voltage | Purpose |
| :--- | :--- |
| 12 V DC | Main power input and motor power |
| 5 V DC | Regulated control circuitry |
| GND | Common electrical reference |

The 12 V supply provides power to the motor driver circuit, while the voltage regulator is intended to provide a stable 5 V supply for the control circuitry.

A common ground reference is required between the microcontroller, motor driver, power supply, and communication interfaces.

---

## 3. Original Power Budget Analysis

The following documentation was developed during the initial electrical design of the Gripper Actuation Node.

### Power Budget Documentation 1

![Power Budget Documentation 1](Image1.png)

*Figure 1. Original power budget documentation.*

### Power Budget Documentation 2

![Power Budget Documentation 2](Image2.png)

*Figure 2. Additional power budget documentation.*

These documents represent the original design analysis. Changes made during hardware development may affect the final power consumption of the system.

---

## 4. Final Hardware Power Requirements

| Component | Voltage Requirement | Function |
| :--- | :--- | :--- |
| Main Power Supply | 12 V DC | System power input |
| PIC18F57Q43 Curiosity Nano | 5 V design target | Microcontroller and control signals |
| LM7805 | 12 V input / 5 V output | Linear voltage regulation |
| FAN8100N | Per datasheet operating limits | Motor driver |
| ES Motor 25SG-370CA-78-EN | 12 V DC rated | Gripper actuation |
| Motor Encoder | Per encoder specifications | Motor feedback |
| Status LEDs | Regulated logic supply | Visual indicators |
| Fuse | Main supply circuit | Overcurrent protection |

The original PCB was designed using the L298HN motor driver. However, due to component availability, the FAN8100N was selected as a replacement and implemented externally on a breadboard.

The replacement motor driver may have different current consumption, voltage drop, and power dissipation characteristics compared to the original component.

---

## 5. Electrical Power Calculations

Electrical power is calculated using the following equation:

$$
P = VI
$$

Where:

- P = Electrical power in watts (W)
- V = Voltage in volts (V)
- I = Current in amperes (A)

### Example 12 V Motor Power Calculation

Assuming a motor operating current of 0.5 A:

$$
P = (12)(0.5)
$$

$$
P = 6.0\ W
$$

### Example 5 V Logic Power Calculation

Assuming a logic circuit current of 0.1 A:

$$
P = (5)(0.1)
$$

$$
P = 0.5\ W
$$

These calculations demonstrate how electrical power is determined. The current values are illustrative assumptions and are not measured hardware results.

---

## 6. Estimated Power Budget

The following table provides an example power budget using assumed operating currents.

| Electrical Load | Voltage | Assumed Current | Calculated Power |
| :--- | ---: | ---: | ---: |
| Motor Supply Branch | 12 V | 500 mA | 6.00 W |
| Regulated Logic Load | 5 V | 100 mA | 0.50 W |
| Linear Regulator Loss | 7 V drop | 100 mA | 0.70 W |
| Total Estimated Input Power | 12 V | 600 mA | 7.20 W |

### Total Estimated Supply Current

$$
I_{total} = 0.5 + 0.1
$$

$$
I_{total} = 0.6\ A
$$

### Total Estimated Input Power

$$
P_{total} = (12)(0.6)
$$

$$
P_{total} = 7.2\ W
$$

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Engineering Note</strong>

<p>
The values in this example are estimates used to demonstrate the power budget calculation process. They exclude additional driver consumption and regulator quiescent current. Actual operating current, startup current, and stall current must be verified through component specifications and hardware measurements.
</p>

</div>

---

## 7. Voltage Regulator Analysis

The LM7805 linear voltage regulator was selected in the electrical design to convert the 12 V input supply into a regulated 5 V output.

| Parameter | Value |
| :--- | :--- |
| Input Voltage | 12 V DC |
| Output Voltage | 5 V DC |
| Voltage Difference | 7 V |
| Regulator Type | Linear |

The power dissipated by a linear voltage regulator can be approximated using:

$$
P_{loss} = (V_{in} - V_{out})I
$$

Using an assumed output current of 100 mA:

$$
P_{loss} = (12-5)(0.1)
$$

$$
P_{loss} = 0.7\ W
$$

### Regulator Efficiency

The approximate theoretical efficiency of the linear voltage regulator is:

$$
\eta = \frac{V_{out}}{V_{in}}\times100
$$

$$
\eta = \frac{5}{12}\times100
$$

$$
\eta = 41.67\%
$$

The remaining input power is primarily dissipated as heat.

A future hardware revision could implement a switching voltage regulator to improve power efficiency and reduce heat generation.

---

## 8. Motor Power Requirements

The final motor selected for the Gripper Actuation Node was the ES Motor 25SG-370CA-78-EN DC gearmotor.

| Motor Specification | Description |
| :--- | :--- |
| Manufacturer | ES Motor |
| Model | 25SG-370CA-78-EN |
| Rated Voltage | 12 V DC |
| Rated Speed | 108 RPM |
| Motor Type | DC Gearmotor |
| Feedback | Integrated Encoder |
| Motor Driver | FAN8100N |

Motor current consumption depends on the mechanical load, motor speed, operating conditions, and commanded duty cycle.

The motor may require additional current during startup or when experiencing increased mechanical resistance.

### PWM Motor Control

Pulse Width Modulation was implemented in the microcontroller firmware to control motor actuation.

| PWM Duty Cycle | Intended Motor Command |
| :--- | :--- |
| 0% | No commanded drive |
| 10% | Low duty cycle |
| 50% | Intermediate duty cycle |
| 100% | Full duty cycle |

PWM adjusts the effective motor drive. Actual motor speed and current depend on the motor characteristics and mechanical load.

---

## 9. Fuse and Electrical Protection

The fuse was included in the main power input design to provide protection against excessive current.

The fuse rating should be selected based on:

- Normal operating current.
- Motor startup current.
- Motor stall current.
- Motor driver current limitations.
- PCB trace current capacity.
- Connector and wire current ratings.
- Power supply capacity.

The selected fuse must support normal system operation while providing appropriate protection against electrical faults.

The final fuse rating must be verified against the actual installed component and measured operating conditions.

---

## 10. Hardware Testing

During hardware development, electrical troubleshooting focused on the following areas:

| Test | Purpose |
| :--- | :--- |
| 12 V Supply | Verify motor power availability |
| 5 V Supply | Verify regulated logic voltage |
| Ground Continuity | Verify common ground connections |
| PWM Signal | Evaluate motor control output |
| Motor Direction Signals | Evaluate forward and reverse commands |
| Motor Driver Output | Evaluate motor actuation |
| UART Signals | Investigate communication between team nodes |

The hardware development process demonstrated the importance of stable power distribution and reliable electrical connections between the custom PCB and external motor driver.

Actual current measurements and thermal performance should be recorded separately when available.

---

## 11. Future Power System Improvements

Future hardware revisions could improve the electrical efficiency, protection, and reliability of the Gripper Actuation Node.

Recommended improvements include:

- Replace the linear voltage regulator with an efficient buck converter.
- Integrate the selected motor driver directly onto the PCB.
- Measure motor operating and startup current.
- Verify motor stall current against driver limitations.
- Implement motor current sensing.
- Implement motor overload protection.
- Improve power supply decoupling.
- Verify the fuse rating.
- Improve PCB power trace routing.
- Reduce unnecessary external jumper wires.

These improvements would help create a more efficient and reliable electrical system.

---

## 12. Downloadable Power Budget Documentation

<div style="border: 1px solid #999; border-top: 5px solid #8C1D40; border-radius: 8px; padding: 20px; margin: 20px 0;">

<h3>Power Budget Resources</h3>

<p>
The following files contain the original power budget documentation developed for the Gripper Actuation Node.
</p>

</div>

| Resource | File Type | Download |
| :--- | :--- | :--- |
| Original Power Budget Calculations | PDF | [Download PDF](Power-Budget_in.pdf) |
| Power Budget Documentation 1 | PNG | [View Image](Image1.png) |
| Power Budget Documentation 2 | PNG | [View Image](Image2.png) |

---

## Conclusion

The power budget analysis helped establish the electrical requirements of the Gripper Actuation Node and provided a foundation for evaluating power distribution, motor operation, voltage regulation, and electrical protection.

Through this project, I improved my understanding of electrical power calculations, voltage regulation, motor control, and the importance of selecting components that meet system power requirements.

Future hardware improvements should focus on reducing power losses, verifying current consumption, and improving motor protection and overall electrical reliability.
