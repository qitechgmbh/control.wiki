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


### Software
*Installation guide provided in Section 5*
+ Rust toolchain (for building backend machine code)
+ Node.js and npm/yarn (for frontend control interface)
+ The project repository cloned locally (it has necessary dependencies and HAL bindings for the devices used in this example )


