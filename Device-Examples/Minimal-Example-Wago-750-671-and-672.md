# WAGO 750-671 / 750-672 Stepper Controller Example
Complete Hardware + Software Walkthrough

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Hardware Setup](#3-hardware-setup)
4. [Software Setup](#4-software-setup)
5. [Demo](#5-demo)
6. [References](#6-references)

---

# 1. Introduction

The WAGO 750-671 / 750-672 Stepper Controller Example is a minimal demonstration showing how to drive a stepper motor via EtherCAT using the QiTech Machine Framework.

It represents one of the simplest possible motor control interactions in the system:

Controlling stepper motor velocity from the QiTech Control Dashboard.

### Model Differences at a Glance

| Feature | 750-671 | 750-672 |
|---------|---------|---------|
| Max Voltage | 50 VDC | 70 VDC |
| Max Current | 5 A | 7.5 A |
| Speed Control Mode | Set via WAGO I/O CHECK config (`Application_Selector = 2`) | Set via Control Byte C1 command (`0x18`) |

---

# 2. Requirements

## 2.1 Hardware

- WAGO 2787-2144 EtherCAT Power Supply
- WAGO 750-354 EtherCAT Coupler
- WAGO 750-602 EtherCAT Power Terminal
- WAGO 750-671 **or** 750-672 EtherCAT Stepper Controller Terminal
- WAGO 750-600 EtherCAT End Module
- WAGO 852-1322 Ethernet Switch
- 24V DC lab power supply (AC/DC adapter)
- Motor power supply (max 50 VDC for 750-671, max 70 VDC for 750-672)
- Bipolar stepper motor (4-wire)
- Linux PC (Ubuntu/Debian recommended)
- Standard Ethernet cables
- Flat screwdriver

## 2.2 Software

- Rust toolchain
- Node.js + npm
- Git
- QiTech Control repository
- EtherCAT HAL (included in repository)
- WAGO I/O CHECK *(750-671 only — required to set Application Selector)*

---

# 3. Hardware Setup

## 3.1 Schematic
<img width="501" height="267" alt="WAGO750_671_schematic" src="https://github.com/user-attachments/assets/9a8dcc4e-2c7d-4e82-b6ba-e73e6b9b2828" />

---

### ⚠ Safety Warning

Always disconnect power before wiring.  
Working on live EtherCAT terminals or motor power lines can cause serious damage or electrical shock.  
Ensure motor power voltage does not exceed the rated maximum for your terminal model.

---

## 3.2 Safe Wiring Procedure

1. Insert a screwdriver straight into the square release hole.
2. Insert the stripped wire into the round opening.
3. Remove the screwdriver — the spring clamp locks the wire.

![Wiring Procedure](assets/wiring.png)

---

## 3.3 Ethernet Switch Wiring

Wire the Ethernet switch:

1. Red wire (+24V) → PWR+
2. Black wire (0V) → RPS−

![Ethernet Switch Wiring](assets/WAGO750_671_switch.JPG)

---

## 3.4 Coupler Wiring

Wire the 750-354 EtherCAT Coupler:

1. Red wire (+24V)
2. Yellow wire (0V)

![Coupler Wiring](assets/WAGO750_671_coupler.JPG)

---

## 3.5 Power Terminal Integration

Slide the 750-602 EtherCAT Power Terminal onto the right side of the 750-354 Coupler until it locks.

Wire as follows:

1. Green wire (Ground) → Terminal 4
2. Red wire (+24V) from 750-602 → Terminal 2
3. Black wire (0V) from 750-602 → Terminal 3
4. Red wire (+24V) from 750-354 → Terminal 6
5. Yellow wire (0V) from 750-354 → Terminal 7

![Power Terminal Wiring](assets/WAGO750_671_power_terminal.JPG)

---

## 3.6 Stepper Controller Terminal Integration

Slide the 750-671 or 750-672 EtherCAT Stepper Terminal onto the right side of the 750-602 until it locks.

Wire as follows:

| Terminal | Connection |
|----------|------------|
| DI1+ | 24V (Enable input — connect to 24V to allow motor operation) |
| DI− | 0V (Ground reference for DI1/DI2) |
| A1, A2 | Motor Winding A (phase A+ and A−) |
| B1, B2 | Motor Winding B (phase B+ and B−) |

Connect the motor power supply positive to the terminal's motor voltage input, and negative to the motor ground.

![stepper_board](https://github.com/user-attachments/assets/d6e3894f-53c5-4770-b1c6-1e20c94765d9)

---

## 3.7 End Module Assembly

Slide the 750-600 EtherCAT End Module onto the right side of the stepper terminal until it locks.

No wiring required.

![End Module Connection](assets/WAGO750_671_end_modul.JPG)

---

## 3.8 Power & Ethernet Connections

### Power

Connect the 2787-2144 power supply to a power outlet.  
Connect the motor power supply to its outlet. **Do not exceed the rated voltage for your terminal.**

### Ethernet

1. PC → 852-1322 Ethernet Switch
2. Switch → 750-354 EtherCAT Coupler

![Ethernet Connection](assets/WAGO750_671_ethernet.JPG)

---

## 3.9 Pre-Configuration (750-671 Only)

The 750-671 requires speed control mode to be activated in WAGO I/O CHECK before use:

1. Connect to the terminal via WAGO I/O CHECK.
2. Set `Application_Selector = 2` (Speed Control).
3. Set `PWM_Period = 0`.
4. Write the configuration to the terminal.

> This step is **not required** for the 750-672 — speed control mode is selected at runtime via the control bytes.

---

# 4. Software Setup

## 4.1 Installation (Ubuntu/Debian)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

sudo apt update
sudo apt install -y npm nodejs git

git clone git@github.com:qitechgmbh/control.git
cd control/electron
npm install
```

---

## 4.2 Running the Backend

```bash
./cargo_run_linux.sh
```

This script:
- Builds the backend
- Grants required system capabilities (raw sockets)
- Starts EtherCAT communication

Ensure all hardware is connected and powered before running.

---

## 4.3 Running the Frontend

```bash
cd electron
npm run start
```

This launches the QiTech Control Dashboard.

---

# 5. Demo

## 5.1 Assigning Devices

After backend and frontend are running, you should see:

- WAGO 750-354 (Coupler)
- WAGO Module (Stepper Controller Terminal)

Steps:

1. Click **Assign** on the WAGO module.
2. Select **Stepper Velocity Machine V1**.
3. Enter a serial number (must not be 0).
4. Click **Write**.

![Device Discovery](assets/WAGO750_671_discovery.png)
![Set Machine](assets/WAGO750_671_setmachine.png)
![Serial Input](assets/WAGO750_671_setserial.png)

---

## 5.2 Configuring Prescalers

Before enabling the motor, configure the frequency and acceleration prescalers.

> ⚠ Prescalers **cannot** be changed while the motor is enabled. Always set them first.

Navigate to:

**Machines → StepperVelocityMachine → Settings**

| Setting | Recommended Starting Value | Effect |
|---------|---------------------------|--------|
| Freq Range Sel | `1` (prescaler 80) | Sets velocity scaling |
| Acc Range Sel | `1` (multiplier 80) | Sets acceleration scaling |
| Acceleration | `10000` | Must be non-zero before enabling |

![Prescaler Settings](assets/WAGO750_671_prescalers.png)

---

## 5.3 Enabling the Motor & Setting Velocity

Navigate to:

**Machines → StepperVelocityMachine**

Steps:

1. Click **Enable** — the controller runs through its initialization sequence (typically 5–10 ms).
2. Once the status shows **Running**, enter a target velocity (e.g., `5000`).
3. Click **Set Velocity**.

Expected behavior:

- The stepper motor begins rotating.
- The **On Speed** indicator lights up once the target velocity is reached.
- The **Actual Velocity** readout updates in real time.

Apply a different velocity value and click **Set Velocity** again to change speed at runtime.

> ℹ Each velocity change internally triggers a new **Start pulse** — this is handled automatically by the firmware.

![Machine Detected](assets/WAGO750_671_machinedetected.png)
![Machine Control - Stopped](assets/WAGO750_671_machinecontrol1.png)
![Machine Control - Running](assets/WAGO750_671_machinecontrol2.png)

---

## 5.4 Disabling the Motor

Click **Disable** in the dashboard.

The motor will decelerate to a stop and the controller will return to the **Off** state.

---

## 5.5 Error Recovery

If an error occurs (e.g., overcurrent, overvoltage), the controller will:

1. Set the **Error** flag in Status Byte S2.
2. Log an error message in the backend console.
3. Automatically attempt to re-enable by restarting the initialization sequence.

If the error persists, check the **LED H** blink pattern on the terminal and refer to the WAGO manual section 3.3 for error codes.

---

# 6. References

This guide incorporates information from official WAGO documentation.

- [WAGO 750-671 Documentation](https://www.wago.com/global/i-o-systems/stepper-controller/p/750-671)
- [WAGO 750-672 Documentation](https://www.wago.com/global/i-o-systems/stepper-controller/p/750-672)
- [WAGO 750-354 Documentation](https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354)
- [WAGO 750-602 Documentation](https://www.wago.com/global/i-o-systems/power-supply/p/750-602)
- [WAGO 750-600 Documentation](https://www.wago.com/global/i-o-systems/end-module/p/750-600)