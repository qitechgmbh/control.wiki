Every machine instance is identified by a vendor, a machine type and a serial number; EtherCAT terminals carry this identity (plus a role) in their EEPROM, while Modbus RTU devices get it from an assignment stored on the panel.

## Overview

| Value | Size | Meaning |
|---|---|---|
| Vendor | u16 | Who defines the machine type. `1` = QiTech, the only vendor in [`vendors.toml`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework_core/vendors.toml). |
| Machine | u16 | The machine type, for example `2` = Winder V2. See [Machine IDs](#machine-ids). |
| Serial | u16 | The individual unit. Together with vendor and machine it forms the unique instance ID, written `vendor:machine:serial` in the logs, for example `1:2:57922`. |
| Role | u16 | EtherCAT only: which part of the machine a terminal is, for example "Bus Coupler" or "1x Stepper Traverse". |

The types live in [`qitech_framework_core/src/ident.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework_core/src/ident.rs): `MachineIdentification { vendor_id, machine_id }` is the type, `MachineInstanceIdentification { machine, serial }` the instance, and `DeviceMachineAssignment { machine, role }` what one terminal stores.

## Machine IDs

The assignment dialogs list machine types from [`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts). These are the types the 4.0 backend builds:

| Machine | Dropdown entry | Machine ID | Backend type | Connected via |
|---|---|---|---|---|
| Winder V2 | Winder V2 | 2 | `WinderV1_Regular` | EtherCAT |
| Winder V2 (EL7031-0030 spool) | Winder V2_SPOOL_7031 | 98 | `WinderV1_7031_Spool` | EtherCAT |
| Extruder V2 | Extruder V2 | 4 | `ExtruderV1` | EtherCAT |
| Extruder V3 | Extruder V3 | 22 | `ExtruderV2` | EtherCAT |
| Aquapath V1 | Aquapath V1 | 9 | `AquapathV1` | EtherCAT |
| Laser V1 | Laser V1 | 6 | `LaserV1` | Modbus RTU (USB serial) |

The EtherCAT dropdown also offers other types (for example Rewinder V1, ID 3). The 4.0 backend has no implementation for them, so terminals assigned to them don't form a machine.

## EtherCAT terminals

### What is stored in the EEPROM

Each terminal of a machine stores four 16-bit words in its EEPROM ([`ethercat_hal/src/machine_ident_read.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/machine_ident_read.rs)):

| EEPROM word | Value |
|---|---|
| `0x0028` | Vendor |
| `0x0029` | Machine |
| `0x002A` | Serial |
| `0x002B` | Role |

All terminals of one machine carry the same vendor, machine and serial, and each has its own role. These words are separate from the terminal's own EtherCAT identity (vendor ID, product code, revision), which the backend uses to pick the terminal driver. A terminal with all four words at `0` counts as unassigned.

### How terminals become a machine

At start-up the framework builds machine instances from what it finds on the bus:

```mermaid
flowchart TB
    subgraph Scan["1. Scan the bus"]
        direction LR
        Bus["EtherCAT terminals"]:::hardware
        Find["<a href='https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/ethercat.rs'>Find the interface,<br/>bus to PreOp</a>"]:::framework
        Drv["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal/src/devices'>Pick a driver<br/>per terminal</a>"]:::lib
        Read["<a href='https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/machine_ident_read.rs'>Read EEPROM<br/>0x0028 to 0x002B</a>"]:::lib
        Bus --> Find --> Drv --> Read
    end
    subgraph Build["2. Build the machines"]
        direction LR
        Group["<a href='https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/ethercat.rs'>Group by vendor,<br/>machine, serial</a>"]:::framework
        Reg["<a href='https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/init.rs'>Look up the<br/>machine type</a>"]:::framework
        Roles["<a href='https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines'>Pick terminals<br/>by role</a>"]:::control
        Op["Bus to Op,<br/>machine runs"]:::framework
        Group --> Reg --> Roles --> Op
    end
    Scan --> Build

    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| Interface discovery, PreOp, grouping | [`qitech_framework/src/runtime/ethercat.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/ethercat.rs) |
| Terminal drivers | [`ethercat_hal/src/devices`](https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal/src/devices) |
| EEPROM read and write | [`ethercat_hal/src/machine_ident_read.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/machine_ident_read.rs) |
| Machine type lookup and build | [`qitech_framework/src/runtime/init.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/init.rs) |
| Machine implementations | [`qitech_control/src/machines`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines) |
| Terminal lookup by role, used by the machine code | [`qitech_framework/src/machine/build/hardware.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/machine/build/hardware.rs) |

1. The framework uses the first Ethernet interface with a link that answers an EtherCAT test frame (it retries every 2 s) and switches the bus to PreOp.
2. Terminals without a driver are logged (`no EtherCAT device implementation`) and ignored.
3. It reads the four identity words from every terminal and groups terminals with the same vendor, machine and serial into one candidate machine.
4. For each group it looks up the machine type. Unknown types, including the group of unassigned terminals, are skipped.
5. The machine's build code asks for its terminals by role. If a role is missing, the machine still shows up in **Setup → Machines**, with the error `expected an EtherCAT device with role <n>` in the **Error** column.
6. The bus switches to Op and the machines start.

Identities are read only at start-up, so every change needs a backend restart.

### Roles

The roles of a machine type and the terminals allowed for each role are defined in `device_roles` in [`properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts), and the machine code in [`qitech_control/src/machines`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines) looks its terminals up by the same numbers. Example, Winder V2:

| Role | Label |
|---|---|
| 0 | Bus Coupler |
| 1 | 2x Digital Output |
| 2 | 1x Stepper Spool |
| 3 | 1x Stepper Traverse |
| 4 | 1x Stepper Puller |

### Assign a terminal

Use this after replacing a terminal or when setting up a new machine.

1. Open **Setup → Troubleshoot** and press **Restart Backend Process Into Preop**. The EEPROM can only be written while the bus is in PreOp.
2. Open **Setup → EtherCat**. The badge next to **Prepare SubDevices** shows `preop` (yellow), and a notice warns that machines don't work in this mode. In any other state the **Assign** buttons stay greyed out.
3. In the **SubDevices** table, find the terminal by **Index**, **Adress** or **Device Name** and press **Assign** in the **Edit Assignment** column.
4. In the **Machine Assignment** dialog:
   - **Maschine**: the machine type, for example `Winder V2`.
   - **Serial**: the machine's serial number (tap the field or **Numpad** for the on-screen keypad). Use the same serial for every terminal of this machine.
   - **Device Role**: only roles that fit this terminal type can be selected. If just one fits, it's preselected.
5. Press **Save**. The identity is written to the terminal's EEPROM. Repeat steps 3 to 5 for every terminal of the machine.
6. Restart the backend so it reads the new identities and leaves PreOp: **Apply & restart** in the dialog of the last terminal saves and restarts in one step. Otherwise use **Setup → Troubleshoot → Restart Backend Process**.
7. Check **Setup → Machines**: the machine is listed without an error.

Moving a terminal to another machine type shows a warning first. **Unassign** writes `0` to all four words, which takes the terminal out of its machine after the next restart.

### qitech.json

When writing, the framework first loads an optional `qitech.json` ([`runtime/utils.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/utils.rs)) from the backend's state directory: `$STATE_DIRECTORY`, which systemd sets to `/var/lib/qitech` on the panel (fallbacks: `$XDG_DATA_HOME`, `$HOME`, the working directory). The file is a JSON array of entries:

```json
[
  { "device_address": 4097, "machine_vendor": 1, "machine_id": 2, "machine_serial": 57922, "role": 3 }
]
```

The new assignment replaces the entry with the same `device_address` (the terminal's configured address) or is appended, and every entry is written to the terminal with that address. The backend never creates or updates this file and doesn't read it at start-up; the EEPROM is the only source of truth. On a standard panel the file doesn't exist.

## Modbus devices

Modbus RTU devices, currently only the laser ([Laser-DRE](Laser-DRE)), have no identity EEPROM. The panel stores which USB serial port belongs to which machine instead ([`qitech_control/src/modbus/assignments.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/modbus/assignments.rs)).

1. Connect the USB serial adapter to the panel.
2. Open **Setup → Modbus**. The **USB Serial Ports** table lists every port. Press **Rescan ports** if the adapter isn't shown yet.
3. Press **Assign** on the port and fill in **Maschine** (only `Laser V1` is offered), **Serial** and **Modbus Slave ID** (1 to 254, the device's unit address).
4. Press **Save**, then restart the backend, or press **Apply & restart**.

The assignment is saved to `/var/lib/qitech/modbus_assignments.json`, keyed by the port's `/dev/serial/by-path` name. That name belongs to the physical USB socket: keep the adapter in the same socket, or assign the new port. An assigned port that is unplugged stays in the table with **Present** off, so it can still be reassigned or unassigned. At start-up the backend starts the laser driver on each port assigned to Laser V1 and logs a warning for assignments to other machine types.

## Rules

- **Unique serials**: give every machine of a type its own serial. Terminals of two machines with the same type and serial end up in one group, and the machine can't tell them apart.
- **Never reuse machine IDs**: a machine ID stays with its machine type for good. Terminals in the field keep old IDs in their EEPROM and would be built as the new type.
- **Vendor 1**: QiTech machine types use vendor `1`. The Setup page always writes vendor 1.
- **Restart after changes**: the backend reads identities and Modbus assignments only at start-up.

For the developer view of machine IDs and roles, see [Adding-A-Machine](Adding-A-Machine). For machines that don't show up, see [Troubleshooting](Troubleshooting).
