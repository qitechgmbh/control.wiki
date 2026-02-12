# Controlling Digital Outputs with WAGO 750-530  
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

Modern industrial PLC systems use distributed fieldbus I/O modules such as the WAGO 750-530 to interface with real-world signals. These modules extend the controller by providing physical input and output channels.

I/O modules exist in various types, including:

- Analog inputs  
- Analog outputs  
- Digital inputs  
- Digital outputs  

From a programming perspective, each channel corresponds to a mapped variable inside the control system.

The WAGO 750-530 provides **eight digital output channels**, each represented as a boolean value (`true` / `false`). These outputs can be used to:

- Switch relays  
- Control indicator lights  
- Drive contactors  
- Activate external devices  

This example demonstrates the simplest possible interaction: toggling the output values on and off using the QiTech Control frontend and observing the corresponding physical signal changes on the module.

---

# 2. Requirements

## 2.1 Hardware

- WAGO 750-530 (8-channel digital output)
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

<img src="assets/WAGO750_530_schematic.png" width="100%">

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

## 3.3 Wiring Steps (Used in This Example)

### 3.3.1 Power Supply

The 750-602 EtherCAT Power Terminal requires 24V DC.  
In this example, a standard 24V AC/DC adapter with a hollow plug is used.

Perform the following wiring on the 750-530:

1. Hollow plug red wire **(+24 V)** → Terminal **6**  
2. Hollow plug black wire **(0 V)** → Terminal **7**

<img src="assets/WAGO750_602_wired.JPG" width="60%">

---

### 3.3.2 Coupler Integration

Slide the 750-602 EtherCAT Power Terminal onto the right side of the 750-354 Coupler until it locks.

<img src="assets/coupler_integrated.JPG" width="60%">
<img src="assets/coupler_locked.JPG" width="60%">

Perform the following wiring:

1. Red wire Terminal **2** of 750-602 → Supply voltage port **(+24 V)** of the 750-354  
2. Black wire Terminal **3** of 750-602 → Supply voltage port **(0 V)** of the 750-354  

<img src="assets/coupler_wired.JPG" width="60%">

---

### 3.3.3 Digital Output Module Integration

Slide the 750-530 EtherCAT Terminal onto the right side of the 750-602 until it locks.

<img src="assets/DO_locked.JPG" width="60%">

---

### 3.3.4 End Module Integration

Slide the 750-600 End Module onto the right side of the 750-530 until it locks.

<img src="assets/End_locked.JPG" width="60%">

---

### 3.3.5 Power & Ethernet Connections

Connect the 24V AC/DC adapter to the hollow plug installed earlier.

<img src="assets/adapter.jpeg" width="60%">

### Ethernet

Connect your PC to one of the Ethernet ports of the 750-354 Coupler.

<img src="assets/Final.JPG" width="60%">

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

---

# 5. Demo

---

## 5.1 Assigning Devices

After backend and frontend are running, open the **EtherCAT** tab.

You should see:

- WAGO 750-354 (Coupler)  
- WAGO 750-530 (Digital Output Terminal)  

For both devices:

1. Click **Assign**
2. Select **Wago DO Test V1**
3. Enter a serial number  
   - Must not be 0  
   - Must be the same for both devices  
4. Click **Write**

<img src="assets/assign_354.png" width="60%">
<img src="assets/assign_530.png" width="60%">

---

Restart the backend.

In the vertical navigation bar, **Wago DO Test** should now appear. Click on it:

<img src="assets/machine_ok.png">

---

You can now toggle the eight outputs of the 750-530:

<img src="assets/control_8DO.png">

---

# 6. Referenced Manuals

- WAGO 750-530 Documentation(https://www.wago.com/global/i-o-systems/8-channel-digital-output/p/750-530#details)
- WAGO 750-354 Documentation(https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354#details)
- WAGO 750-602 Documentation(https://www.wago.com/global/i-o-systems/power-supply/p/750-602#details)
- WAGO 750-600 Documentation(https://www.wago.com/global/i-o-systems/end-module/p/750-600#details)
