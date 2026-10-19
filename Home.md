# QiTech Control

QiTech Control runs QiTech's industrial machines. A Rust backend drives the hardware over EtherCAT and Modbus, while an Electron + React interface lets the operator run the machine. Each machine is described by a schema and built on the same framework, so a new machine type doesn't need changes to the core.

[![Watch the video](https://img.youtube.com/vi/KwC9g2Vn_Lc/maxresdefault.jpg)](https://www.youtube.com/watch?v=KwC9g2Vn_Lc)

## How it fits together

Control is the top of a three-layer stack:
- **control** (this repository): the QiTech machines, their controllers, the API and the operator UI.
- **[qitech_framework](https://github.com/qitechgmbh/qitech_framework)**: the machine runtime, which builds machines from their schemas and steps them every cycle.
- **[qitech_lib](https://github.com/qitechgmbh/qitech_lib)**: the hardware layer, with the EtherCAT master, terminal drivers, typed IO and Modbus.

<img width="1080" alt="Software Diagram" src="https://github.com/user-attachments/assets/6dbea9b4-83be-4c56-a768-48abd3493634" />

The runtime steps every machine once per cycle and exchanges process data with the hardware. The API, the live-data feed and the UI run on a separate async side, which talks to the runtime only through messages. A slow client or network therefore never stalls the machine cycle. See [Architecture](Architecture) for the details.

## Start here

| I want to… | Go to |
|---|---|
| Install or update a panel | [Installation and Updates](Installation-and-Updates) |
| Set up a development environment | [Getting Started](Getting-Started) |
| Connect hardware and assign it to a machine | [Identification](Identification) |
| Control a machine from my own software | [API](API) |
| Build a new machine | [Adding a Machine](Adding-A-Machine) |
| Understand how a QiTech machine works | [All Machines](QiTech-Machines): [Winder](Winder), [Extruder](Extruder), [Aquapath](Aquapath), [Laser](Laser) |
| Work on control itself | [Architecture](Architecture), [Contributing](Contributing), [Code Style](Code-Style) |
| Fix a problem on a machine | [Troubleshooting](Troubleshooting) |

## FAQ

**What does it run on?**
An industrial panel PC running QiTech OS, a NixOS system that ships the kernel (fully preemptible, with CPU cores reserved for the EtherCAT threads), the backend service and the kiosk UI. See [Installation and Updates](Installation-and-Updates).

**What hardware does it support?**
EtherCAT terminals from Beckhoff, WAGO and others, plus Modbus RTU devices such as the QiTech laser. The drivers live in qitech_lib; see its [list of EtherCAT terminals](https://github.com/qitechgmbh/qitech_lib/wiki/EtherCAT--Terminals).

**Can I run it without hardware?**
Partly. The backend and the UI start without an EtherCAT bus (`ETHERCAT_ENABLED=false`), but no machines are built, because there are no mock machines. See [Getting Started](Getting-Started).

**How do I control a machine programmatically?**
Send commands through the REST API and receive live data over Socket.IO. See [API](API).

**How do I add a new machine?**
Write a schema, implement the framework's machine traits, register the machine, then add its UI. See [Adding a Machine](Adding-A-Machine).

**Where does the hardware layer live?**
The EtherCAT master, terminal drivers and typed IO are in [qitech_lib](https://github.com/qitechgmbh/qitech_lib/wiki). The machine runtime and the machine traits are in [qitech_framework](https://github.com/qitechgmbh/qitech_framework/wiki). Control contains the QiTech machines, the API and the UI.
