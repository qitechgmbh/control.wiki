**⚠️UNFINISHED⚠️**
@TODO 
1. Add images for setup in software
2. Proofread everything

A complete hardware + software walk-through-

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Hardware Setup](#3-hardware-setup)
4. [Software Setup](#4-software-setup)
5. [Demo](#5-demo)
6. [References](#6-references)

---

## 1. Introduction
The WAGO 750-1506 Display Example is a minimal demonstation showing how to display the digital inputs and set the digital outputs on a WAGO 750-1506 EtherCAT terminal using the QiTech machine framework.
It represents the simplest possible hardware interaction in the system:
Displaying the Digital Inputs using the QiTech Control Dashboard.
## 2. Requirements

### Hardware
- WAGO **2787-2144 EtherCAT**
- WAGO **750-354 EtherCAT Coupler**
- WAGO **750-602 EtherCAT Power Terminal**
- WAGO **750-1506 EtherCAT Terminal** (8-Channel Digital In/Out)
- WAGO **750-600 EtherCAT Endmodule**
- WAGO **852-1322 Ethernet-Switch**
- **24V DC Lab power supply**(AC/DC adapter)
- A **Linux PC** (Ubuntu/Debian recommended)  
- Standard Ethernet cable  
- Flat screwdriver  



---

### Software
*(Installation steps in Section 4)*

- Rust tollchain
- Node-js + npm
- Git
- QiTech Control repository
- EtherCAT HAL *(include inside repo)*

## 3. Hardware Setup

### 3.1 Schematic

![](assets/WAGO750_1506_schematic.png)

---

#### ⚠️ Safety Warning  
Always disconnect power before wiring.  
Working on live EtherCAT terminals can cause serious damage or electrical shock.

### 3.2.1 Safe Wiring Procedure (Beckhoff Recommended)
1. Insert a screwdriver **straight** into the square release hole.  
2. Insert the stripped wire into the round opening.  
3. Remove the screwdriver — the spring clamp locks the wire.

![](assets/wiring.png)

---

### 3.2.2 Wiring Steps (Used in This Example)

We supply power to the other devices by using the **750-602 EtherCAT Power Terminal**

Perform the following wiring on the Ethernet-Switch:

1. Red wire (+24V) → PWR+
2. Black wire (0V) → RPS-
 
#### **Figure 1 —**
<img src="assets/WAGO750_402_switch.JPG" width="400">

---

### 3.3 WAGO Wiring the Coupler

Wire the **750-354 EtherCAT Coupler** to the power supply
1. red wire (+24V)
2. yellow (0V)

#### **Figure 2 —**
<img src="assets/WAGO750_402_coupler.JPG" width="400">

---

### 3.4 750-602 EtherCAT Power Terminal Integration

Slide the **750-602 EtherCAT Power Terminal** onto the **right side of the 750-354 Coupler** until it locks.

Next We need to wire the EtherCat Power Terminal

Perform the next wiring Steps:

1. Green wire (Ground) → **Terminal4**
2. Red wire (+24V) from  **750-602 EtherCAT Power Terminal** → **Terminal 2**
3. Black wire(0V) from **750-602 EtherCAT Power Terminal** → **Terminal 3**
4. Red wire (+24V) from **750-354 EtherCAT Coupler** → **Terminal 6**
5. Yellow wire (0V) from **750-354 EtherCAT Coupler** → **Terminal 7**

#### **Figure 3 — Wiring**
<img src="assets/WAGO750_402_power_terminal.JPG" width="400">

---

## 3.5 750-402 EtherCAT Terminal Integration

Slide the **750-1506 EtherCAT Terminal** onto to **right side of the 750-602 EtherCAT Power Terminal** until it locks.

Wire from any output terminal (9-16) to any input terminal (1-8)

#### **Figure 4 — Wiring**
<img width="1024" height="1024" alt="1" src="https://github.com/user-attachments/assets/f007d721-7112-411e-abc9-f34d765022b3" />


## 3.6 750-600 Final Assemly

Slide the **750-600 EtherCAT Endmodule** onto to **right side of the 7750-1506 EtherCAT Terminal** until it locks.

No further wiring is required

#### **Figure 5 — 750-1506 + 750-600 Connected**
<img width="1024" height="1024" alt="2" src="https://github.com/user-attachments/assets/9e772a52-1b79-4fef-9acd-1c905a1e5b07" />


## 3.7 Power & Ethernet 

### Power

Connect the 2787-2144 power supply to the power outlet

### Ethernet

Use a standard LAN cable to connect to your PC → **852-1322 Ethernet-Switch** 

And another from **852-1322 Ethernet-Switch** → **750-354 EtherCAT Coupler**

#### **Figure 6 — Ethernet**
<img src="assets/WAGO750_402_ethernet.JPG" width="400">

## 4. Software Setup

### 4.1 Installing on Ubuntu/Debian
Paste this into your terminal:

```bash
# Press Enter when prompted
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

sudo apt update
sudo apt install -y npm nodejs git

git clone git@github.com:qitechgmbh/control.git
cd control/electron
npm install
```
### 4.2 Running the Backend
```bash
./cargo_run_linux.sh
```
This script:

- Builds the backend

- Grants required system capabilities (raw sockets)

- Starts EtherCAT communication

Ensure the WAGO750-1506 is connected.

### 4.3 Running the Frontend
```bash
cd electron
npm run start
```

This launches the QiTech Control dashboard.

## 5. Demo

### 5.1 Assigning Devices in the Dashboard

Once the backend + frontend are running, you should see:

- WAGO750-354 (Coupler)

- wago module (Digital Input Terminal)

![](assets/WAGO750_1506_discovery.png)

Steps:

- Click Assign on the wago module

- Select Digital Input Machine V1
 
![](assets/WAGO750_1506_setmachine.png)


- Enter a serial number other than 0

![](assets/WAGO750_1506_serial.png)

- Click Write

### 5.2 Displaying LED
Navigate to:

Machines → DigitalInputMachine

![](assets/WAGO750_1506_machinedetected.png)

You will see this interface:

![](assets/WAGO750_1506_machinecontrol1.png)

Now you can apply a Voltage of the Range of 15V-30V (+24V recommended) from the DC lab power supply to the Terminal.
The Terminal can read the digital input, which is signaled by the LED on the Terminal and should be displayed in the Control software.

In our example it lights up the first LED

![](assets/WAGO750_1506_machinecontrol2.png)

## 6. References
This guide incorporates information from official WAGO documentation.
All diagrams, product names, and figures belong to Beckhoff Automation GmbH & Co. KG and are used here solely for educational purposes.

Referenced Manuals

[WAGO 750-1506 Documentation](https://www.wago.com/global/i-o-systems/8-channel-digital-input-output/p/750-1506#details)

[WAGO 750-354 Documentation](https://www.wago.com/de/io-systeme/feldbuskoppler-ethercat/p/750-354#details)

[WAGO 750-602 Documentation](https://www.wago.com/de/io-systeme/potentialeinspeisung/p/750-602#details)

[WAGO 750-354 Documentation](https://www.wago.com/de/io-systeme/endmodul/p/750-600#details)