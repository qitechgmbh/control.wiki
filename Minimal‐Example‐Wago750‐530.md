Controlling Digital Outputs with WAGO 750-530 with the QiTech machine framework(hardware and software walkthrough)
-- 
## Table of Contents
1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Hardware Setup](#3-hardware-setup)
4. [Software Setup](#4-software-setup)
5. [Demo](#5-demo)
6. [References](#6-references)
--- 
## 1.Introduction

Modern industrial PLC systems use distributed fieldbus I/O modules such as the WAGO 750-530 to interface with real-world signals. These modules extend the controller by providing physical input and output channels.

I/O modules exist in various types, including analog inputs, analog outputs, digital inputs, and digital outputs. From a programming perspective, each channel corresponds to a mapped variable inside the control system.

The WAGO 750-530 provides **eight digital output channels**, each represented as a boolean value (`true` / `false`). These outputs can be used to switch relays, control indicator lights, drive contactors, or activate external devices.

This example demonstrates the simplest possible interaction: toggling the output values on and off using the QiTech Control frontend and observing the corresponding physical signal changes on the module.
## 2.Requirements
### Hardware 
- WAGO 750-530
- WAGO 750-602
- WAGO 750-554
- WAGO 750-600
- 24 V DC power source (an AC/DC adapter with 24 V output is sufficient for this example)
- Connecting wires (0.5–1.5 mm² recommended) and DC hollow plug
- Linux PC (Ubuntu/Debian recommended)
- Ethernet cable    
- Flat-head screwdriver

--- 

### Software
*Installation guide provided in Section 4*
+ Rust toolchain (for building backend machine code)
+ Node.js and npm/yarn (for frontend control interface)
+ The project repository cloned locally (it has necessary dependencies and HAL bindings for the devices used in this example )

## 3. Hardware Setup

### 3.1 Schematic
![](assets/WAGO750_530_schematic.png)

---
#### ⚠️ Safety Warning  
Always disconnect power before wiring.  
Working on live EtherCAT terminals can cause serious damage or electrical shock.

#### 3.2 Safe Wiring Procedure Safe Wiring Procedure 
1. Insert a screwdriver **straight** into the square release hole.  
2. Insert the stripped wire into the round opening.  
3. Remove the screwdriver — the spring clamp locks the wire.

![](assets/wiring.png)

---


### 3.2 Wiring Steps (Used in This Example)
#### 3.2.1 Power supply
We supply power to the other devices by using the **750-602 EtherCAT Power Terminal**,this device requires a 24V DC. In this example we use a standar AC/DC 24V adapter and a hollow plug (similar to this product: https://www.amazon.de/dp/B093FTFZ8Q). This is a simple and efficient way for an example of this scale. 

Perform the following wiring on the 750 530:
1. Hollow plug red wire **(+24 V)** → Terminal **6**  
2. Hollow plug black wire **(0 V)** → Terminal **7**  

![750 602 Wiring](assets/WAGO750_602_wired.JPG)

#### 3.2.2 Coupler intergration


Slide the 750-602 EtherCAT Power Terminal onto the right side of the 750-354 Coupler until it locks.

![Coupler Integration](assets/coupler_integrated.JPG)
![](assets/coupler_locked.JPG)

Perform the following wiring:
1. Red wire Terminal **2** of 750 602 → supply voltage port **(+24 V)** of the 750 354
1. BLack wire Terminal **3** of 750 602 → supply voltage port **(0 V)** of the 750 354

![Coupler Wired](assets/coupler_wired.JPG)
---
#### 3.2.3 Digital Output module integration:

Slide the 750-530 EtherCAT Terminal onto the right side of the 750-602 until it locks.

![Digital Output module integrated](assets/DO_locked.JPG)

#### 3.2.4 End Module Integration
Slide the 750-600 EtherCAT Terminal onto the right side of the 750-530 until it locks.

![End module integrated](assets/End_locked.JPG)

#### 3.2.5 Power & Ethernet Connections
Plug an 24V AC/DC adapter to the hollow plug previously installed to the power supply.

![24V Adapter](assets/adapter.jpeg)

### Ethernet
Connect your PC to one of the Ethernet ports of the 750-354 Coupler

![Complete setup](assets/Final.JPG)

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


## 5.1 Assigning Devices

After backend and frontend are running, you should see in the EtherCat tab:

- WAGO 750-354 (Coupler)
- WAGO 750-530 (Digital Output Terminal)

For both devices:

1. Click Assign on the WAGO module
2. Select Wago DO Test V1
3. Enter a serial number (must not be 0 and must be the same for both devices)
4. Click Write

Finally restart the backend, on the vertical navigation bar Wago DO Test should appear.Click on it:

**You can now toggle the eight outputs of the 750_530.**

# 6. Referenced Manuals

[WAGO 750-530 Documentation](https://www.wago.com/global/i-o-systems/8-channel-digital-output/p/750-530)

[WAGO 750-354 Documentation](https://www.wago.com/global/i-o-systems/fieldbus-coupler-ethercat/p/750-354)

[WAGO 750-602 Documentation](https://www.wago.com/global/i-o-systems/power-supply/p/750-602)

[WAGO 750-600 Documentation](https://www.wago.com/global/i-o-systems/end-module/p/750-600)

