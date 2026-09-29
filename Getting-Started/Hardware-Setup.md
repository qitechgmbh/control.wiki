This page lists the hardware a QiTech Control setup needs and explains how the backend finds it.

## Safety first

> **Disconnect power before wiring.** Working on live terminals can damage the hardware or give you an electric shock. Only qualified people should wire mains-powered parts such as inverters and heaters.

- Switch off and unplug the 24 V supply (and mains, where present) before adding, removing or rewiring terminals.
- Push the screwdriver straight into the square release opening, insert the stripped wire into the round opening, then pull the screwdriver out. The spring clamp locks the wire.
- Check the wiring against the machine's electrical diagram before you switch the power back on.

## What you need

| Part | Purpose |
|---|---|
| Panel PC | Runs QiTech OS, the backend and the operator UI ([Installation and updates](Installation-and-Updates)). x86_64 with at least 4 CPU cores: cores 2 and 3 are reserved for real-time work. |
| Dedicated Ethernet port | Used only for EtherCAT. Don't connect it to a network switch or your LAN. |
| EK1100 EtherCAT coupler + terminals | One coupler per machine, with the digital, analog, temperature and motor terminals that machine needs (see [QiTech machines](QiTech-Machines)). The end of the rail is closed with an end terminal. |
| EL6021 serial terminal | RS-485 link from the EtherCAT bus to the Mitsubishi inverter on the extruders ([Mitsubishi inverter](Mitsubishi-Inverter)). |
| USB–RS485 adapter | Modbus RTU devices on a USB port, such as the laser ([Laser DRE](Laser-DRE)). |
| 24 V power supply | Powers the coupler, the terminals and the field side. |

## Wiring the EtherCAT line

EtherCAT is a line: frames leave the panel, pass every terminal and come back.

1. Connect the panel's EtherCAT port to the **IN** port (X1) of the first EK1100.
2. For a second coupler, connect **OUT** (X2) of the first to **IN** of the next.
3. Snap the terminals onto the rail to the right of each coupler, with the end terminal last.

A wrong port or a broken link stops the whole line, see [Troubleshooting](Troubleshooting#ethercat-shows-no-terminals).

## How control finds the hardware

1. **Interfaces up.** At startup the backend sets every `en*`/`eth*` interface up ([`interface.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control_core/src/interface.rs)).
2. **Interface discovery.** The runtime sends an EtherCAT test frame on every wired interface that has a link and takes the first one that answers ([`interface_discovery.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/interface_discovery.rs)). If none answers, it retries every 2 s. You don't configure the port.
3. **Terminal drivers.** The EtherCAT master reads each terminal's identity (vendor, product code, revision) from its EEPROM and picks the matching driver.
4. **Machines.** Each terminal also carries a machine identification (machine type, serial number and role) in its EEPROM. Terminals with the same machine and serial form one machine instance, see [Identification](Identification#ethercat-terminals).
5. **Cycle.** The bus then runs with a 1 ms cycle, synchronised by distributed clocks ([Performance and stability](Performance-Stability)).

Modbus RTU devices work differently: you assign a USB serial port to a machine in **Setup → Modbus**, see [Identification](Identification#modbus-devices).

## A real setup

A standard mini PC with a touch display on the monitor arm runs QiTech OS and the operator UI. One EtherCAT cable chains the terminal stations of all machines in the line (the notes in the picture are in German).

<img src="assets/control-setup-mini-pc.jpg" alt="Topology of a QiTech line: mini PC with touch display, EtherCAT cable chaining the terminal stations of winder, water bath and extruder" width="480">

## Supported terminals

Drivers for EtherCAT terminals and Modbus devices live in `qitech_lib`:

- [EtherCAT terminals](https://github.com/qitechgmbh/qitech_lib/wiki/EtherCAT--Terminals): the terminals with drivers.
- [lib architecture](https://github.com/qitechgmbh/qitech_lib/wiki/Architecture): how the device layer works.
