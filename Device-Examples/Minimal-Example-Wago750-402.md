# WAGO 750-402 Display Example  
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

The WAGO 750-402 Display Example is a minimal demonstration showing how to display digital inputs from a WAGO 750-402 EtherCAT terminal using the QiTech Machine Framework.

It represents the simplest possible hardware interaction in the system:

Displaying digital inputs in the QiTech Control Dashboard.

---

# 2. Requirements

## 2.1 Hardware

- WAGO 2787-2144 EtherCAT Power Supply
- WAGO 750-354 EtherCAT Coupler
- WAGO 750-602 EtherCAT Power Terminal
- WAGO 750-402 EtherCAT Terminal (4-channel digital input)
- WAGO 750-600 EtherCAT End Module
- WAGO 852-1322 Ethernet Switch
- 24V DC lab power supply (AC/DC adapter)
- Linux PC (Ubuntu/Debian recommended)
- Standard Ethernet cables
- Flat screwdriver

## 2.2 Software

- Rust toolchain
- Node.js + npm
- Git
- QiTech Control repository
- EtherCAT HAL (included in repository)

---

# 3. Hardware Setup

## 3.1 Schematic

![WAGO 750-402 Schematic](assets/WAGO750_402_schematic.png)

---

### ⚠ Safety Warning

Always disconnect power before wiring.  
Working on live EtherCAT terminals can cause serious damage or electrical shock.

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

![Ethernet Switch Wiring](assets/WAGO750_402_switch.JPG)

---

## 3.4 Coupler Wiring

Wire the 750-354 EtherCAT Coupler:

1. Red wire (+24V)
2. Yellow wire (0V)

![Coupler Wiring](assets/WAGO750_402_coupler.JPG)

---

## 3.5 Power Terminal Integration

Slide the 750-602 EtherCAT Power Terminal onto the right side of the 750-354 Coupler until it locks.

Wire as follows:

1. Green wire (Ground) → Terminal 4
2. Red wire (+24V) from 750-602 → Terminal 2
3. Black wire (0V) from 750-602 → Terminal 3
4. Red wire (+24V) from 750-354 → Terminal 6
5. Yellow wire (0V) from 750-354 → Terminal 7

![Power Terminal Wiring](assets/WAGO750_402_power_terminal.JPG)

---

## 3.6 750-402 Terminal Integration

Slide the 750-402 EtherCAT Terminal onto the right side of the 750-602 until it locks.

Wire from the 24V DC lab power supply → Terminal 1.

![750-402 Wiring](assets/WAGO750_402_terminal.JPG)

---

## 3.7 End Module Assembly

Slide the 750-600 EtherCAT End Module onto the right side of the 750-402 Terminal until it locks.

No wiring required.

![End Module Connection](assets/WAGO750_402_end_modul.JPG)

---

## 3.8 Power & Ethernet Connections

### Power

Connect the 2787-2144 power supply to a power outlet.

### Ethernet

1. PC → 852-1322 Ethernet Switch
2. Switch → 750-354 EtherCAT Coupler

![Ethernet Connection](assets/WAGO750_402_ethernet.JPG)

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

Ensure the hardware is connected before running.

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
- WAGO Module (Digital Input Terminal)

Steps:

1. Click Assign on the WAGO module
2. Select Digital Input Machine V1
3. Enter a serial number (must not be 0)
4. Click Write

![Device Discovery](assets/WAGO750_402_discovery.png)
![Set Machine](assets/WAGO750_402_setmachine.png)
![Serial Input](assets/WAGO750_402_serserial.png)

---

## 5.2 Displaying Digital Inputs

Navigate to:

Machines → DigitalInputMachine

Apply 15V–30V (24V recommended) to Terminal 1.

Expected behavior:

- The terminal LED lights up
- The input state is shown in the Control software

![Machine Detected](assets/WAGO750_402_machinedetected.png)
![Machine Control](assets/WAGO750_402_machinecontrol1.png)
![LED Active](assets/WAGO750_402_machinecontrol2.png)

---

# 6. References

This guide incorporates information from official WAGO documentation.

- [WAGO 750-402 Documentation](https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354)
- [WAGO 750-354 Documentation](https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354)
- [WAGO 750-602 Documentation](https://www.wago.com/global/i-o-systems/power-supply/p/750-602)
- [WAGO 750-600 Documentation](https://www.wago.com/global/i-o-systems/end-module/p/750-600)