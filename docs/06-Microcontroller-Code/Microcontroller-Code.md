
# Microcontroller Code

<div style="background: linear-gradient(135deg, #8C1D40, #59112A); padding: 25px; border-radius: 10px; border-bottom: 5px solid #FFC627; color: white;">
<h1 style="color: white; margin: 0;">Microcontroller Programming</h1>
<p style="color: #FFC627; font-size: 18px;">Gripper Actuation Node | Embedded Software</p>
<p>Emmanuel Garcia | Team 104 | RAS 304 – Fall 2026</p>
</div>

## 1. Introduction

The firmware controls the Gripper Actuation Node using a PIC18F57Q43 Curiosity Nano and an external FAN8100N motor driver. It implements bidirectional motor commands, software PWM, UART telemetry, and a latched software emergency-stop command.

## 2. Development Environment

| Item | Description |
| --- | --- |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| IDE | MPLAB X |
| Compiler | XC8 |
| Configuration | MPLAB Code Configurator (MCC) |
| Language | Embedded C |
| Motor driver | FAN8100N |
| Communication | UART2 |

## 3. Pin Configuration

| PIC Pin | Function |
| --- | --- |
| RA6 | Forward control and software PWM |
| RA5 | Reverse control and software PWM |
| RA7 | Unused; configured as input |
| RD2 | UART2 TX |
| RD3 | UART2 RX |
| GND | Common ground |

## 4. Motor Operating Sequence

| Step | Command | Duty cycle | Approximate duration |
| --- | --- | ---: | ---: |
| 1 | Forward | 100% | 2 s |
| 2 | Stop | 0% | 2 s |
| 3 | Reverse | 100% | 2 s |
| 4 | Stop | 0% | 2 s |
| 5 | Forward | 50% | 2 s |
| 6 | Stop | 0% | 2 s |
| 7 | Reverse | 50% | 2 s |
| 8 | Stop | 0% | 2 s |

The sequence repeats until an emergency-stop condition occurs. Duty cycle is a commanded value, not a measured motor speed.

## 5. UART Communication and Emergency Stop

The firmware sends motor direction and commanded duty-cycle information to Sakiya's Bus Master and User Interface Node. The M field represents forward (F), reverse (R), or stop (S). The E field contains the commanded duty cycle, not measured encoder feedback.

When the firmware receives the `!` character or detects UART receive overflow, it latches the emergency-stop flag and sets both motor control outputs low. The normal sequence does not resume until the microcontroller is reset. This is a software stop command; physical stopping performance and independent hardware safety protection have not been verified here.

## 6. Complete Microcontroller Source Code

The following is the complete `main.c` from the uploaded MPLAB X project archive.

```c

#include <xc.h>
#include <stdint.h>
#include <stdbool.h>
#include "mcc_generated_files/system/system.h"
#include "mcc_generated_files/uart/uart2.h"

#ifndef _XTAL_FREQ
#define _XTAL_FREQ 64000000UL
#endif

// Motor control pins
#define FWD LATAbits.LATA6
#define REV LATAbits.LATA5

static const char *txMessage = "";
static bool emergencyStop = false;

// Stop motor
static void Motor_Stop(void)
{
    FWD = 0;
    REV = 0;
}

// Check for emergency stop from Sakiya
static void Check_EStop(void)
{
    // Stop on UART receive overflow
    if (U2ERRIRbits.RXFOIF)
    {
        emergencyStop = true;
        Motor_Stop();
    }

    while (UART2_IsRxReady())
    {
        uint8_t received = UART2_Read();

        if (received == '!')
        {
            emergencyStop = true;
            Motor_Stop();
        }
    }
}

// Non-blocking UART transmission
static void UART_Task(void)
{
    Check_EStop();

    if (*txMessage != '\0')
    {
        if (UART2_IsTxReady())
        {
            UART2_Write((uint8_t)*txMessage);
            txMessage++;
        }
    }
}

// Motor control and UART communication
static void Run_Motor(char direction, uint8_t speed)
{
    const char *message;

    Motor_Stop();

    Check_EStop();

    if (emergencyStop)
    {
        return;
    }

    // Select message for Sakiya
    if (direction == 'F')
    {
        message = (speed == 100) ?
            "\nM:F\nE:100\n" : "\nM:F\nE:50\n";
    }
    else if (direction == 'R')
    {
        message = (speed == 100) ?
            "\nM:R\nE:100\n" : "\nM:R\nE:50\n";
    }
    else
    {
        message = "\nM:S\nE:0\n";
    }

    txMessage = message;

    // Run for approximately 2 seconds
    for (uint16_t i = 0; i < 2000; i++)
    {
        Check_EStop();

        if (emergencyStop)
        {
            Motor_Stop();
            return;
        }

        // Send status every 100 ms
        if ((i % 100) == 0 && *txMessage == '\0')
        {
            txMessage = message;
        }

        // Forward
        if (direction == 'F' && speed > 0)
        {
            REV = 0;
            FWD = 1;
        }

        // Reverse
        else if (direction == 'R' && speed > 0)
        {
            FWD = 0;
            REV = 1;
        }

        // Stop
        else
        {
            Motor_Stop();
        }

        UART_Task();

        if (emergencyStop)
        {
            Motor_Stop();
            return;
        }

        __delay_us(500);

        // Software PWM for 50% speed
        if (speed < 100)
        {
            Motor_Stop();
        }

        UART_Task();

        if (emergencyStop)
        {
            Motor_Stop();
            return;
        }

        __delay_us(500);
    }

    Motor_Stop();
}

int main(void)
{
    SYSTEM_Initialize();

    // Initialize UART2 manually
    UART2_Initialize();
    UART2_Enable();
    UART2_TransmitEnable();

    // Enable UART2 receiver
    U2CON0bits.RXEN = 1;

    // Initialize motor outputs
    FWD = 0;
    REV = 0;

    // Configure motor pins
    ANSELAbits.ANSELA5 = 0;
    ANSELAbits.ANSELA6 = 0;

    TRISAbits.TRISA5 = 0;
    TRISAbits.TRISA6 = 0;

    // RA7 unused
    TRISAbits.TRISA7 = 1;

    // RD2 UART TX
    ANSELDbits.ANSELD2 = 0;
    TRISDbits.TRISD2 = 0;

    // RD3 UART RX
    ANSELDbits.ANSELD3 = 0;
    TRISDbits.TRISD3 = 1;

    Motor_Stop();

    // Startup delay with E-STOP monitoring
    for (uint16_t i = 0; i < 4000; i++)
    {
        Check_EStop();
        __delay_us(500);
    }

    while (1)
    {
        // Emergency stop remains latched
        if (emergencyStop)
        {
            Motor_Stop();

            // Tell Sakiya the motor is stopped
            txMessage = "\nM:S\nE:0\n";

            for (uint16_t i = 0; i < 200; i++)
            {
                UART_Task();
                __delay_us(500);
            }

            continue;
        }

        // Forward 100%
        Run_Motor('F', 100);

        // Stop
        Run_Motor('S', 0);

        // Reverse 100%
        Run_Motor('R', 100);

        // Stop
        Run_Motor('S', 0);

        // Forward 50%
        Run_Motor('F', 50);

        // Stop
        Run_Motor('S', 0);

        // Reverse 50%
        Run_Motor('R', 50);

        // Stop
        Run_Motor('S', 0);
    }

    return 0;
}
```

## 7. Subsystem Hardware Verification

| Verification item | Intended demonstration |
| --- | --- |
| Power check | Verify input and regulated supply voltages using a multimeter |
| Programming | Program the PIC using USB and MPLAB X |
| Connector check | Verify assigned GPIO signals and pin 8 ground |
| Forward and reverse | Demonstrate motor rotation in both directions |
| State change | Demonstrate direction change in response to a sensed input |
| PWM | Demonstrate different commanded duty cycles |
| UART | Demonstrate motor status communication |
| Emergency stop | Verify response to the received stop command |

The source code implements a timed motor sequence and UART stop handling. It does not implement direction reversal triggered by a sensed input. Successful physical tests must be documented separately.

## 8. Download Complete MPLAB X Project

[Download GRIPPERPROJECT.X.zip](GRIPPERPROJECT.X.zip)

The archive contains the project used for this firmware documentation, including the main C source and project files.

## 9. Conclusion

This firmware development provided experience with embedded C, GPIO configuration, bidirectional motor control, software PWM, and UART communication between robotic subsystems.
