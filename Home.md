# QiTech Control - Documentation Wiki

Welcome to the QiTech Control documentation! This wiki provides comprehensive information about the open-source industrial control framework.

## 🚀 Quick Start

- **New Users**: Start with [Getting Started](Getting-Started)
- **Developers**: See Developer Guides section below
- **Machine Setup**: Check out [Adding a Machine](Adding-A-Machine)

## 📚 Documentation

### 🏗️ Architecture
Learn about the system design, control loop, and architectural patterns.

- [Architecture Overview](Architecture-Overview) - System design and component interaction
- [Control Loop](Control-Loop) - Real-time control loop implementation
- [Threading](Threading) - Threading model and concurrency
- [Actors](Actors) - Actor-based architecture patterns

### 🔌 EtherCAT
Everything about EtherCAT protocol, devices, and hardware integration.

- [EtherCAT Basics](Ethercat-Basics) - Introduction to EtherCAT protocol
- [Devices](Devices) - Supported device catalog
- [PDO (Process Data Objects)](Pdo) - PDO configuration and usage
- [CoE (CAN over EtherCAT)](Coe) - CoE protocol details
- [IO Configuration](Io) - Input/Output setup and management
- [Mitsubishi Inverter](Mitsubishi-Inverter) - Mitsubishi inverter integration
- [Wiring Mitsubishi](Wiring-Mitsubishi) - Wiring diagrams and setup

### ⚙️ System Features
Core system capabilities and APIs.

- [REST API](Rest-Api) - HTTP API reference
- [Logging](Logging) - Logging system and debugging
- [Identification](Identification) - Device identification system
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### 👨‍💻 Developer Guides
Guides for developers working on or with QiTech Control.

- [Getting Started](Getting-Started) - Development environment setup
- [Adding a Machine](Adding-A-Machine) - How to add new machine configurations
- [Code Style Backend](Code-Style-Backend) - Rust coding conventions
- [Performance & Stability](Performance-Stability) - Performance optimization guide
- [Testing (Memtest)](Testing-Memtest) - Testing procedures
- [Presets](Presets) - Configuration presets
- [Xtrem Protocol](Xtrem-Protocol) - Xtrem communication protocol

### 📝 Device Examples
Step-by-step minimal examples for different EtherCAT devices.

**Beckhoff Terminals:**
- [EL2004](Minimal-Example-El2004) - Digital output terminal (4-channel)
- [EL3021](Minimal-Example-El3021) - Analog input terminal (single-ended)
- [EL7031 Motor](Minimal-Example-El7031-Motor) - Stepper motor control

**WAGO Terminals:**
- [WAGO 750-455](Minimal-Example-Wago-750-455) - Incremental encoder module
- [WAGO 750-402](Minimal-Example-Wago750-402) - Digital input module

### 🏭 Machines
Machine-specific configurations and documentation.

- [Laser DRE](Laser-DRE) - Laser DRE machine documentation

## 🐧 NixOS

Documentation for the custom NixOS-based operating system is available in the main repository under `/docs/nixos/`.

## 🔗 External Resources

- [GitHub Repository](https://github.com/qitechgmbh/control)
- [Video Demo](https://www.youtube.com/watch?v=KI3YeBwfV-s)
- [Full Explainer Video](https://youtu.be/55egCAkQgyM)

## 📝 Contributing

This is an open-source project. Contributions are welcome! Please refer to the main repository for contribution guidelines.
