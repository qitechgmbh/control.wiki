# QiTech Control

QiTech Control runs QiTech's industrial machines. A Rust backend drives the hardware over EtherCAT and Modbus, while an Electron + React interface lets the operator run the machine. Each machine is described by a schema and built on the same framework, so a new machine type doesn't need changes to the core.

[![Watch the video](https://img.youtube.com/vi/KwC9g2Vn_Lc/maxresdefault.jpg)](https://www.youtube.com/watch?v=KwC9g2Vn_Lc)

## How it fits together

Control is the top of a three-layer stack:
- **control** (this repository): the QiTech machines, their controllers, the API and the operator UI.
- **[qitech_framework](https://github.com/qitechgmbh/qitech_framework)**: the machine runtime, which builds machines from their schemas and steps them every cycle.
- **[qitech_lib](https://github.com/qitechgmbh/qitech_lib)**: the hardware layer, with the EtherCAT master, terminal drivers, typed IO and Modbus.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 700, "padding": 24, "nodeSpacing": 60, "rankSpacing": 70}, "themeVariables": {"fontFamily": "Arial, Helvetica, sans-serif", "fontSize": "15px"}}}%%
flowchart TB
  OP["Operator"]:::person

  subgraph sg_pc["<span style='display:inline-block;width:660px;text-align:left;color:#94a3b8'>Panel PC with QiTech OS</span>"]
    subgraph sg_control["<span style='display:inline-block;width:600px;text-align:left;color:#22c55e'>control</span>"]
      UI["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/electron' style='color:#1d4ed8'><u>Operator UI</u></a><br/>Electron + React"]:::control
      API["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/api' style='color:#1d4ed8'><u>API</u></a><br/>REST commands in<br/>Socket.IO live data out"]:::control
      MACH["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/machines' style='color:#1d4ed8'><u>Machines</u></a><br/>business logic for Winder,<br/>Extruder, Aquapath, Laser"]:::control
    end

    subgraph sg_framework["<span style='display:inline-block;width:600px;text-align:left;color:#eab308'>qitech_framework</span>"]
      FW["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime' style='color:#1d4ed8'><u>Runtime</u></a> + <a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_hub' style='color:#1d4ed8'><u>Hub</u></a><br/>tick loop, requests and reports"]:::framework
    end

    subgraph sg_lib["<span style='display:inline-block;width:600px;text-align:left;color:#ef4444'>qitech_lib</span>"]
      HAL["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal' style='color:#1d4ed8'><u>ethercat_hal</u></a><br/>EtherCAT master, terminal drivers, typed IO<br/><small>+ <a href='https://github.com/qitechgmbh/qitech_lib/tree/main/modbus' style='color:#1d4ed8'><u>modbus</u></a> for RTU devices</small>"]:::lib
    end
  end

  HW["<span style='display:inline-block;width:260px'>EtherCAT terminals<br/>+ Modbus RTU devices</span>"]:::hardware

  OP <-->|"<span style='display:inline-block;padding:6px 12px;background:#334155;color:#f1f5f9;border-radius:6px'>presses buttons<br/>sees live data</span>"| UI
  UI <--> API
  UI ~~~ MACH
  API <-->|"<span style='display:inline-block;padding:6px 12px;background:#334155;color:#f1f5f9;border-radius:6px'>requests<br/>reports</span>"| FW
  MACH <-->|"<span style='display:inline-block;padding:6px 12px;background:#334155;color:#f1f5f9;border-radius:6px'>instructions<br/>status updates</span>"| FW
  FW <-->|"<span style='display:inline-block;padding:6px 12px;background:#334155;color:#f1f5f9;border-radius:6px'>outputs<br/>inputs</span>"| HAL
  HAL <-->|"<span style='display:inline-block;padding:6px 12px;background:#334155;color:#f1f5f9;border-radius:6px'>process data every 1 ms</span>"| HW

  classDef person fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
  classDef control fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d
  classDef framework fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#713f12
  classDef lib fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d
  classDef hardware fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#4c1d95
  style sg_pc fill:none,stroke:#94a3b8,stroke-width:2px,stroke-dasharray:6 4,color:#94a3b8
  style sg_control fill:none,stroke:#22c55e,stroke-width:2px,color:#22c55e
  style sg_framework fill:none,stroke:#eab308,stroke-width:2px,color:#eab308
  style sg_lib fill:none,stroke:#ef4444,stroke-width:2px,color:#ef4444
  linkStyle 0,1,3,4,5,6 stroke:#94a3b8,stroke-width:2px
```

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
