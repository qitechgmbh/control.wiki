Welcome to the QiTech Control documentation. This wiki provides comprehensive information about the open-source industrial machine control framework built with Rust and React.

## Overview

QiTech Control is a real-time industrial control software designed for EtherCAT-based automation systems. It features a Rust backend for deterministic control loops and a React/Electron frontend for machine operation and monitoring.

![QiTech Architecture](https://github.com/user-attachments/assets/ba692f96-8c50-4a23-a471-3024c95dbc60)

## Quick Start

**For New Users:**
- Start with the [Getting Started](Getting-Started) guide to set up your development environment
- Follow a [Hardware Example](Hardware-Examples) tutorial for hands-on learning
- Understand the [Architecture Overview](Architecture-Overview) to grasp system design

**For Developers:**
- Review [Code Style Backend](Code-Style-Backend) for Rust conventions
- Learn how to [Add a Machine](Adding-A-Machine) configuration
- Explore the [REST API](Rest-Api) reference for integration

**For Machine Operators:**
- View the [QiTech Machines](QiTech-Machines) catalog
- Check [Troubleshooting](Troubleshooting) for common issues


[![QiTech Minimal Example](https://img.youtube.com/vi/1EgyobfOCH4/maxresdefault.jpg)](https://www.youtube.com/watch?v=1EgyobfOCH4)
*Hier klicken, um das Video auf YouTube anzusehen.*


## Documentation

### Architecture

Understanding the system design, control loop implementation, and architectural patterns.

- [Architecture Overview](Architecture-Overview) - System design and component interaction
- [Control Loop](Control-Loop) - Real-time control loop implementation
- [Threading](Threading) - Threading model and concurrency
- [Actors](Actors) - Actor-based architecture patterns

### EtherCAT

EtherCAT protocol fundamentals, device integration, and hardware abstraction.

- [EtherCAT Basics](Ethercat-Basics) - Introduction to EtherCAT protocol
- [Devices](Devices) - Supported device catalog
- [PDO (Process Data Objects)](Pdo) - PDO configuration and usage
- [CoE (CAN over EtherCAT)](Coe) - CoE protocol details
- [IO Configuration](Io) - Input/Output setup and management
- [Mitsubishi Inverter](Mitsubishi-Inverter) - Mitsubishi inverter integration
- [Wiring Mitsubishi](Wiring-Mitsubishi) - Wiring diagrams and setup

### System Features

Core system capabilities, APIs, and operational features.

- [REST API](Rest-Api) - HTTP API reference
- [Logging](Logging) - Logging system and debugging
- [Identification](Identification) - Device identification system
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### Developing QiTech

Resources for developers working on or with QiTech Control.

- [Getting Started](Getting-Started) - Development environment setup
- [Adding a Machine](Adding-A-Machine) - Creating new machine configurations
- [Adding a minimal machine e.G. for WAGO 750-531](Implementing-a-new-minimal-machine-on-the-example-of-a-4CH-digital-output) - Step by step instructions on how to use the boilerplate templates for adding a minimal machine
- [Code Style Backend](Code-Style-Backend) - Rust coding conventions
- [Performance & Stability](Performance-Stability) - Performance optimization guide
- [Testing (Memtest)](Testing-Memtest) - Testing procedures
- [Presets](Presets) - Configuration presets
- [Xtrem Protocol](Xtrem-Protocol) - Xtrem communication protocol
- [Wago 750-671 & 750-672](Wago-Stepper-Controller) - Wago Stepper Controllers

### Device Examples

Minimal working examples for common EtherCAT devices.

#### Beckhoff Terminals
- [EL2004](Minimal-Example-El2004) - Digital output terminal (4-channel)
- [EL3021](Minimal-Example-El3021) - Analog input terminal (1-channel)
- [EL7031 Motor](Minimal-Example-El7031-Motor) - Stepper motor control(1-channel motion interface)

#### WAGO Terminals
- [WAGO 750-455](Minimal-Example-Wago-750-455) - Analog input module (4-channel, incremental encoder)
- [WAGO 750-402](Minimal-Example-Wago750-402) - Digital input terminal (4-channel)
- [WAGO 750-430](Minimal-Example-Wago750-430) - Digital input terminal (8-channel)
- [WAGO 750-460](Minimal-Example-Wago-750-460) - Analog input module (4-channel, Pt100 RTD)
- [WAGO 750-1506](Minimal‐Example‐Wago750‐1506) - Digital input/output terminal (8-channel each)
- [WAGO 750-530](Minimal‐Example‐Wago750‐530) - Digital output module(8-channel)
- [WAGO 750-501](Minimal‐Example‐Wago750‐501) - Digital output module(2-channel)
- [WAGO 750-553](Minimal-Example-Wago-750-553) - Analog output module (4-channel, 0–20 mA)
- [WAGO 750-671 & WAGO-750-672](Minimal-Example-Wago-750-671-and-672) - Stepper Controllers
- [WAGO 750-652](Minimal-Example-WAGO-750‐652) - WAGO serial interface
- [WAGO 750-430 + 750-530](Wago-DIO-Separate) - Digital I/O separate machine (8-ch input + 8-ch output)
### Machines

Machine-specific configurations and documentation.

- [Laser DRE](Laser-DRE) - Laser DRE machine documentation

## External Resources

- [GitHub Repository](https://github.com/qitechgmbh/control)
- [Video Demo](https://www.youtube.com/watch?v=KI3YeBwfV-s)
- [Full Explainer Video](https://youtu.be/55egCAkQgyM)
