# QiTech Control - Documentation Wiki

Welcome to the QiTech Control documentation! This wiki provides comprehensive information about the open-source industrial control framework.

## 🚀 Quick Start

- **New Users**: Start with [Getting Started](Developer-Guides/Getting-Started)
- **Developers**: See [Developer Guides](Developer-Guides)
- **Machine Setup**: Check out [Adding a Machine](Developer-Guides/Adding-A-Machine)

## 📚 Documentation

### 🏗️ [Architecture](Architecture)
Learn about the system design, control loop, and architectural patterns.

- [Architecture Overview](Architecture/Architecture-Overview) - System design and component interaction
- [Control Loop](Architecture/Control-Loop) - Real-time control loop implementation
- [Threading](Architecture/Threading) - Threading model and concurrency
- [Actors](Architecture/Actors) - Actor-based architecture patterns

### 🔌 [EtherCAT](EtherCAT)
Everything about EtherCAT protocol, devices, and hardware integration.

- [EtherCAT Basics](EtherCAT/Ethercat-Basics) - Introduction to EtherCAT protocol
- [Devices](EtherCAT/Devices) - Supported device catalog
- [PDO (Process Data Objects)](EtherCAT/Pdo) - PDO configuration and usage
- [CoE (CAN over EtherCAT)](EtherCAT/Coe) - CoE protocol details
- [IO Configuration](EtherCAT/Io) - Input/Output setup and management
- [Mitsubishi Inverter](EtherCAT/Mitsubishi-Inverter) - Mitsubishi inverter integration
- [Wiring Mitsubishi](EtherCAT/Wiring-Mitsubishi) - Wiring diagrams and setup

### ⚙️ [System Features](System-Features)
Core system capabilities and APIs.

- [REST API](System-Features/Rest-Api) - HTTP API reference
- [Logging](System-Features/Logging) - Logging system and debugging
- [Identification](System-Features/Identification) - Device identification system
- [Troubleshooting](System-Features/Troubleshooting) - Common issues and solutions

### 👨‍💻 [Developer Guides](Developer-Guides)
Guides for developers working on or with QiTech Control.

- [Getting Started](Developer-Guides/Getting-Started) - Development environment setup
- [Adding a Machine](Developer-Guides/Adding-A-Machine) - How to add new machine configurations
- [Code Style Backend](Developer-Guides/Code-Style-Backend) - Rust coding conventions
- [Performance & Stability](Developer-Guides/Performance-Stability) - Performance optimization guide
- [Testing (Memtest)](Developer-Guides/Testing-Memtest) - Testing procedures
- [Presets](Developer-Guides/Presets) - Configuration presets
- [Xtrem Protocol](Developer-Guides/Xtrem-Protocol) - Xtrem communication protocol

### 📝 [Device Examples](Device-Examples)
Step-by-step minimal examples for different EtherCAT devices.

**Beckhoff Terminals:**
- [EL2004](Device-Examples/Minimal-Example-El2004) - Digital output terminal (4-channel)
- [EL3021](Device-Examples/Minimal-Example-El3021) - Analog input terminal (single-ended)
- [EL7031 Motor](Device-Examples/Minimal-Example-El7031-Motor) - Stepper motor control

**WAGO Terminals:**
- [WAGO 750-455](Device-Examples/Minimal-Example-Wago-750-455) - Incremental encoder module
- [WAGO 750-402](Device-Examples/Minimal-Example-Wago750-402) - Digital input module

### 🏭 [Machines](Machines)
Machine-specific configurations and documentation.

- [Laser DRE](Machines/Laser-DRE) - Laser DRE machine documentation

## 🐧 NixOS

Documentation for the custom NixOS-based operating system is available in the main repository under `/docs/nixos/`.

## 🔗 External Resources

- [GitHub Repository](https://github.com/qitechgmbh/control)
- [Video Demo](https://www.youtube.com/watch?v=KI3YeBwfV-s)
- [Full Explainer Video](https://youtu.be/55egCAkQgyM)

## 📝 Contributing

This is an open-source project. Contributions are welcome! Please refer to the main repository for contribution guidelines.
