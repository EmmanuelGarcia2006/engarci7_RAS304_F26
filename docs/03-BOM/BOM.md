
# Bill of Materials

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">

<h1 style="color: white; margin: 0;">
Bill of Materials (BOM)
</h1>

<p style="color: #FFC627; font-size: 18px;">
Gripper Actuation Node | Final Hardware Inventory
</p>

<p style="margin-bottom: 0;">
Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026
</p>

</div>

## Introduction

The Bill of Materials documents the electronic and mechanical components associated with the development of the Gripper Actuation Node.

The BOM includes component descriptions, quantities, manufacturer part numbers, supplier information, prototype costs, production costs, and schematic reference designators.

Throughout the semester, several components were changed due to component availability, hardware development, and prototype integration. The updated BOM reflects these changes and distinguishes the original design from the final hardware implementation.

---

## Final Bill of Materials

![Final Bill of Materials](final-bom.png)

*Figure 1. Updated Bill of Materials for the Gripper Actuation Node.*

The final BOM uses the original RAS 304 Bill of Materials template and includes the components associated with the custom PCB and external motor driver assembly.

<div style="border-left: 5px solid #FFC627; background: rgba(255,198,39,0.08); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Download Final Bill of Materials</strong>

<p>
The complete Excel spreadsheet is available for reviewing component quantities, part numbers, supplier information, and cost calculations.
</p>

<a href="final-bom.xlsx" download style="display: inline-block; background: #8C1D40; color: white; padding: 12px 20px; border-radius: 6px; text-decoration: none; font-weight: bold;">
Download Excel BOM (.xlsx)
</a>

</div>

---

## Final Major Components

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 12px; margin: 20px 0;">

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong>PIC18F57Q43</strong><br>
Microcontroller
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong>FAN8100N</strong><br>
Motor Driver
</div>

<div style="border: 1px solid #999; border-top: 4px solid #8C1D40; border-radius: 8px; padding: 15px; text-align: center;">
<strong>12 V DC</strong><br>
Gearmotor Rating
</div>

<div style="border: 1px solid #999; border-top: 4px solid #FFC627; border-radius: 8px; padding: 15px; text-align: center;">
<strong>Custom PCB</strong><br>
Hardware Integration
</div>

</div>

| Component | Part Number | Purpose | Implementation |
| :--- | :--- | :--- | :--- |
| Microcontroller | PIC18F57Q43 Curiosity Nano | Main subsystem controller | Custom PCB |
| Motor Driver | FAN8100N | Bidirectional motor control | External breadboard |
| DC Gearmotor | 25SG-370CA-78-EN | Mechanical actuation | External actuator |
| Voltage Regulator | LM7805 | Logic voltage regulation | PCB design |
| Original PCB Motor Driver | L298HN | Originally intended motor control | Not populated |
| Custom PCB | Gripper Actuation PCB | Electrical integration | Final prototype |

---

## Supporting Electronic Components

The PCB design includes additional electronic components for power regulation, electrical protection, debugging, and subsystem communication.

| Component | Purpose |
| :--- | :--- |
| Resistors | Current limiting and signal conditioning |
| Capacitors | Power supply filtering and decoupling |
| Fuse | Input overcurrent protection |
| Red LED | Motor activity indication |
| Yellow LED | System status indication |
| Pushbutton | Manual debugging input |
| Diodes | Circuit protection |
| Ribbon Cable Connector | Inter-subsystem connections |
| Power Connector | External power supply connection |
| GPIO Headers | Additional electrical connections |
| Test Points | Electrical measurements and troubleshooting |

Detailed quantities, electrical values, and part numbers are documented in the updated Excel BOM.

---

## External Prototype Components

The final prototype includes components located outside the manufactured PCB.

| Component | Purpose |
| :--- | :--- |
| FAN8100N H-Bridge | Motor direction and PWM-based control |
| ES Motor DC Gearmotor | Mechanical gripper actuation |
| Solderless Breadboard | External motor driver assembly |
| Jumper Wires | Connections between the PCB and external hardware |

The external breadboard was necessary because the originally selected L298HN motor driver was unavailable within the required project timeline.

---

## Original Bill of Materials

![Original Bill of Materials](BOM.png)

*Figure 2. Original Bill of Materials developed during the initial component selection stage.*

The original BOM included the Cytron MD13S motor driver, Pololu 25D gearmotor, PIC18F57Q43 microcontroller, voltage regulator, and supporting electronic components.

As the project progressed, the motor driver and actuator selections were modified to accommodate component availability and hardware implementation requirements.

---

## Design Changes

| Design Element | Original Selection | Final Selection |
| :--- | :--- | :--- |
| Initial Motor Driver | Cytron MD13S | FAN8100N |
| PCB Motor Driver | L298HN | External FAN8100N |
| DC Gearmotor | Pololu 25D | ES Motor 25SG-370CA-78-EN |
| Motor Driver Integration | Integrated PCB Design | External Breadboard |
| Hardware Assembly | Proposed Design | Custom PCB and External Components |

<div style="border-left: 5px solid #8C1D40; background: rgba(140,29,64,0.06); padding: 18px; border-radius: 5px; margin: 20px 0;">

<strong>Engineering Design Modification</strong>

<p>
The L298HN was incorporated into the manufactured PCB design. However, due to component delivery constraints, the FAN8100N was selected as an alternative motor driver and connected externally using a breadboard.
</p>

<p>
This modification allowed hardware development to continue while requiring additional electrical connections and changes to the embedded software.
</p>

</div>

---

## Unpopulated and Replaced Components

| Component | Implementation Status | Reason |
| :--- | :--- | :--- |
| Cytron MD13S | Replaced | Original motor driver selection |
| Pololu 25D Gearmotor | Replaced | Final actuator selection changed |
| L298HN | Not populated | Component delivery constraints |
| FAN8100N | External breadboard | Replacement motor driver |
| ES Motor Gearmotor | Final actuator | Selected for final prototype |

Documenting these changes provides a clear distinction between the original component selection, manufactured PCB design, and final prototype.

---

## Cost Analysis

The original Bill of Materials included the following estimated component costs.

| Component | Quantity | Unit Cost | Total Cost |
| :--- | :---: | ---: | ---: |
| Cytron MD13S | 2 | $15.30 | $30.60 |
| Pololu 25D Gearmotor | 1 | $19.95 | $19.95 |
| Remaining Original Components | Various | $0.00 Listed | $0.00 |
| **Original Estimated Total** | | | **$50.55** |

The original estimated total does not represent the final prototype cost because several components were replaced during hardware development.

### Final Prototype Cost

The updated Excel BOM documents the prototype and production cost information for the final hardware.

The cost calculations use the following relationships:

**Total Prototype Cost = Quantity × Unit Prototype Cost**

**Total Production Cost = Quantity × Unit Production Cost**

Components provided by Arizona State University may have no direct purchasing cost to the student. However, their replacement costs should still be considered when estimating future production costs.

The updated BOM spreadsheet provides the detailed cost breakdown.

---

## Engineering Importance of the BOM

Maintaining an accurate Bill of Materials is important for:

- Component purchasing and inventory management.
- PCB assembly and manufacturing.
- Hardware troubleshooting.
- Prototype and production cost estimation.
- Component replacement and maintenance.
- Future hardware revisions.
- Reproducing the Gripper Actuation Node.

The BOM also provides a record of the engineering decisions made throughout the semester.

---

## Conclusion

The Bill of Materials documents the components associated with the development and implementation of the Gripper Actuation Node.

Updating the BOM was necessary because of changes in component availability, motor driver selection, actuator selection, and hardware integration.

This process improved my understanding of component purchasing, cost estimation, hardware documentation, and the importance of maintaining accurate engineering records.
