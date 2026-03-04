# Serial Communication with WAGO 750-652
Complete Hardware + Software Walkthrough

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Hardware Setup](#3-hardware-setup)
4. [Software Setup](#4-software-setup)
5. [Demo](#5-demo)
6. [Referenced Manuals](#6-referenced-manuals)

---

# 1. Introduction

Modern industrial PLC systems use distributed fieldbus I/O modules such as the WAGO 750-652 to interface with Motors or other Serial Devices. From a programming perspective, each channel corresponds to a control struct and input/output buffers.

The WAGO 750-652 provides one serial channel. Which can be used to:
- Control any Serial Device
- Read Sensor Data over serial 
- Send Control signals to PC over serial
- Control an Inverter 
...

This example demonstrates the simplest possible interaction: Sending a message in bytes over the serial connection, and displaying any message received.
---

# 2. Requirements

## 2.1 Hardware

- WAGO 750-652 (1-channel serial Terminal)
- WAGO 750-602 EtherCAT Power Terminal
- WAGO 750-354 EtherCAT Coupler
- WAGO 750-600 End Module
- 24 V DC power source (AC/DC adapter with 24 V output is sufficient)
- Connecting wires (0.5–1.5 mm² recommended)
- DC hollow plug
- Linux PC (Ubuntu/Debian recommended)
- Ethernet cable
- Flat-head screwdriver

---

## 2.2 Software

(Installation guide provided in Section 4)

- Rust toolchain (backend machine code)
- Node.js + npm/yarn (frontend interface)
- Project repository cloned locally (includes HAL bindings and dependencies)

---

# 3. Hardware Setup

---

## 3.1 Schematic

![](assets/750-652.png)

---

### ⚠️ Safety Warning

Always disconnect power before wiring.  
Working on live EtherCAT terminals can cause serious damage or electrical shock.

---

## 3.2 Safe Wiring Procedure

1. Insert a screwdriver **straight** into the square release hole.  
2. Insert the stripped wire into the round opening.  
3. Remove the screwdriver — the spring clamp locks the wire.

<img src="assets/wiring.png" width="100%">

---

## 3.3 Power Supply

The 750-602 EtherCAT Power Terminal requires 24V DC.  
In this example, a standard 24V AC/DC adapter with a hollow plug is used.

Perform the following wiring on the 750-652:

1. Hollow plug red wire **(+24 V)** → Terminal **6**  
2. Hollow plug black wire **(0 V)** → Terminal **7**

<img src="assets/WAGO750_602_wired.JPG" width="60%">

---

## 3.4 Coupler Integration

Slide the 750-602 EtherCAT Power Terminal onto the right side of the 750-354 Coupler until it locks.

<img src="assets/coupler_integrated.JPG" width="60%">
<img src="assets/coupler_locked.JPG" width="60%">

Perform the following wiring:

1. Red wire Terminal **2** of 750-602 → Supply voltage port **(+24 V)** of the 750-354  
2. Black wire Terminal **3** of 750-602 → Supply voltage port **(0 V)** of the 750-354  

<img src="assets/coupler_wired.JPG" width="60%">

---

## 3.5 Digital Output Module Integration

Slide the 750-652 EtherCAT Terminal onto the right side of the 750-602 until it locks.
 


---

## 3.6 End Module Integration

Slide the 750-600 End Module onto the right side of the 750-652 until it locks.



---

## 3.7 Power 

Connect the 24V AC/DC adapter to the hollow plug installed earlier.

<img src="assets/adapter.jpeg" width="60%">

## 3.8 Ethernet

Connect your PC to one of the Ethernet ports of the 750-354 Coupler.



---

# 4. Software Setup

---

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

# 5. Configuration of the Serial Interface
In the case of most "complex" Wago I/O Terminals with configuration it is handled through Wago I/O Check.

For Demonstration purposes we configure 48 byte process image, rs485 half-duplex, a baudrate of 19200bps, 8 data-bits, 1 stop-bits and no parity:

<img width="1425" height="744" alt="Screenshot 2026-03-02 130758" src="https://github.com/user-attachments/assets/fab78ef0-b4b2-448e-9e9b-ea48bba3eeab" />

If you wish to communicate with the serial terminal, then these settings have to match the settings the communication partner has. 


---

# 6. Demo

---

## 6.1 Assigning Devices

After backend and frontend are running, open the **EtherCAT** tab.

You should see:

- WAGO 750-354 (Coupler)  
- WAGO 750-652 Serial Terminal

For both devices:

1. Click **Assign**
2. Select **Wago Serial V1**
3. Enter a serial number  
   - Must not be 0  
   - Must be the same for both devices  
4. Click **Write**



---

Restart the backend.

In the vertical navigation bar, **Wago Serial Test** should now appear. Click on it:
<img width="1448" height="948" alt="Vertical Bar Wago Serial Machine" src="https://github.com/user-attachments/assets/7323b2b6-3464-4662-9b68-ed984ed9fac8" />

---

You can send a message of up to 22 character length by typing into the input field and pressing send.
Here you can also see any data received by the serial terminal:
<img width="1185" height="757" alt="image" src="https://github.com/user-attachments/assets/e7db630d-5e2a-4a25-8fd1-515712e0dea1" />


To send and receive you can use any program you wish.
In this example we have used putty as it is an easy to use program for something like this.
After configuring the settings and pressing Open, a Terminal Window opens in which you can type to send data and in which you also receive the message of the 750-652:

<img width="848" height="781" alt="Screenshot From 2026-03-03 12-46-20" src="https://github.com/user-attachments/assets/24e72d2f-b2db-4db3-b815-e01036cdf44e" />




---

# 7. Referenced Manuals

- [WAGO 750-652 Documentation](https://www.wago.com/de-en/io-systems/4-channel-digital-input/p/750-652)
- [WAGO 750-354 Documentation](https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354)
- [WAGO 750-602 Documentation](https://www.wago.com/global/i-o-systems/power-supply/p/750-602)
- [WAGO 750-600 Documentation](https://www.wago.com/global/i-o-systems/end-module/p/750-600)
