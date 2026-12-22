The extruder's screw motor is driven by a Mitsubishi FR-CS80 inverter, which QiTech Control runs over Modbus RTU through a Beckhoff EL6021 serial terminal.

| UI name | Software type | Machine ID | Motor | Gearbox (motor : screw) |
|---|---|---|---|---|
| Extruder V2 | `ExtruderV1` | 4 | 4-pole | 34 : 1 |
| Extruder V3 | `ExtruderV2` | 22 | 2-pole | 30 : 1 |

Both extruders use the same inverter driver. For the extruder software as a whole see [Extruder](Extruder); for operating the machine see the [Extruder-Manual](Extruder-Manual).

## How the software talks to the inverter

```mermaid
flowchart TB
    subgraph SW["QiTech Control, extruder act loop"]
        direction LR
        SSC["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/screw_speed_controller.rs'>ScrewSpeedController</a>"]:::control
        CS80["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/mitsubishi_cs80/mod.rs'>MitsubishiCS80</a><br/>software model of the inverter:<br/>register requests, priorities"]:::control
        MSI["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/modbus/modbus_serial_interface.rs'>ModbusSerialInterface</a><br/>RTU framing, timing"]:::control
        EL["<a href='https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/devices/beckhoff_modules/el6021.rs'>EL6021 driver</a>"]:::lib
        SSC -- "start, stop, Hz" --> CS80
        CS80 --> MSI
        MSI --> EL
    end
    subgraph HW["Hardware"]
        direction LR
        TERM["EL6021 terminal<br/>RS-485 half duplex"]:::hardware
        INV["FR-CS80 inverter<br/>PU connector"]:::hardware
        MOTOR["Screw motor"]:::hardware
        TERM -- "RJ45 cable" --> INV
        INV --> MOTOR
    end
    SW -- "EtherCAT process data" --> HW
    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

- `MitsubishiCS80` is not the inverter or a hardware driver. It's the software side of the inverter protocol, in the extruder's code: it turns start, stop and a frequency in Hz into Modbus register requests, queues them by priority, and keeps the last status it read back. The only hardware driver in the chain is the EL6021 driver, which moves the bytes into the terminal's process data.
- The Modbus RTU framing is QiTech Control's own ([modbus/](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/modbus)). It runs synchronously inside the extruder's `act` loop and exchanges bytes through the EL6021's process data. The async Modbus client in qitech_lib (used for host serial ports) is not involved.
- When the machine is built, the software writes the EL6021's CoE configuration: RS-485 half duplex, 19200 baud, 8E1, RTS on, transfer-rate optimisation on, standard 22-byte process data.
- As soon as the serial link is up, the software sends an inverter reset. After that, every `act` cycle queues a status read and a motor-status read; start, stop and frequency writes are queued when the screw controller asks for them. The thermal load and `Pr. 9` are read once per second, the fault code only while a fault is active.

## Serial settings

The inverter must match the fixed settings of the software. The EL6021 side is configured by the software; the inverter side has to be set on the inverter (see [Inverter parameters](#inverter-parameters)).

| Setting | Software (EL6021, `mitsubishi_cs80`) | Inverter parameter |
|---|---|---|
| Protocol | Modbus RTU | `Pr. 549` = 1 |
| Slave address | 1 | `Pr. 117` = 1 |
| Baud rate | 19200 bps | `Pr. 118` = 192 |
| Data frame | 8 data bits, even parity, 1 stop bit (8E1) | `Pr. 119` = 0, `Pr. 120` = 2 |
| Wiring | RS-485, 2-wire half duplex | [Wiring](#wiring) |

## Registers used

Register numbers follow Mitsubishi's numbering; the address in the Modbus frame is the register number minus 40001. The software uses function code `0x03` (read holding registers) and `0x06` (write single register).

| Register | Frame address | Access | Used for |
|---|---|---|---|
| 40002 | `0x0001` | write `1` | Inverter reset. Sent once when the serial link comes up and on the `inverter.reset` command. No response is expected. |
| 40009 | `0x0008` | write | Run command: `1` = stop, `2` = forward rotation (STF), `4` = reverse rotation (STR) |
| 40009 | `0x0008` | read | Inverter status bits, polled every cycle |
| 40014 | `0x000D` | write | Running frequency (RAM), in 0.01 Hz |
| 40201–40203 | `0x00C8`–`0x00CA` | read | Output frequency (0.01 Hz), output current (0.01 A), output voltage (0.1 V) |
| 40261–40262 | `0x0104`–`0x0105` | read | Thermal load of the motor and of the inverter, in % of the trip level |
| 40501 | `0x01F4` | read | Code of the latest fault |
| 41009 | `0x03F0` | read | `Pr. 9`, the current the motor overload protection is set to (0.01 A) |

**Direction:** the gearbox inverts the rotation. A screw direction of `forward` sends *reverse rotation* (STR) to the inverter, `reverse` sends *forward rotation* (STF). The inverter must therefore allow both directions (`Pr. 78` = 0).

**Status bits** (register 40009, read) are published as state properties:

| Bit | State property | Meaning |
|---|---|---|
| b0 | `inverter.running` | RUN: inverter running |
| b1 | `inverter.forward_running` | Forward rotation |
| b2 | `inverter.reverse_running` | Reverse rotation |
| b3 | `inverter.up_to_frequency` | SU: output has reached the set frequency |
| b4 | `inverter.overload_warning` | OL: stall prevention is active, the inverter slows the motor down to limit the current |
| b5 | `inverter.no_function` | Not assigned |
| b6 | `inverter.output_frequency_detection` | FU: output frequency detection |
| b7 | `inverter.abc_fault` | ABC: fault output |
| b15 | `inverter.fault_occurence` | A fault has occurred |

The motor readings end up in the measurements `motor.frequency`, `motor.current`, `motor.voltage`, `motor.power` (voltage × current) and `motor.rpm` (screw speed derived from the output frequency, the motor poles and the gearbox). The overload values are described under [Overload protection](#overload-protection).

### Request scheduling

- Each request type has one slot. Queuing a request that is already waiting replaces its data (for example the newest frequency), so nothing piles up.
- The waiting request with the highest priority is sent next. Every time a request is passed over, its priority goes up by one, so low-priority reads still get through.
- Priorities, highest first: stop and reset; start and frequency write; motor-status read; status, fault code, thermal load and `Pr. 9` reads.
- Between frames the software waits the transmission time of the last frame, a 3.5-character silent time (computed from the EL6021's baud rate and data frame) and the inverter's processing time: 12 ms for commands and monitoring, 30 ms for reading a parameter (`Pr. 9`), 900 ms after a reset.
- If the inverter rejects a request with a Modbus exception, the software drops that request and carries on.

## Wiring

The EL6021 is connected to the inverter's PU connector (RJ45) with a standard Ethernet cable (T568B colours). For RS-485 half duplex, the inverter's send and receive lines are bridged in pairs on the EL6021.

| RJ45 pin | Wire colour | Inverter signal | EL6021 terminal point |
|---|---|---|---|
| 1 | White/orange | SG (ground) | 3 (bridged with pin 7) |
| 2 | Orange | PU power supply | not connected |
| 3 | White/green | RDA (inverter receive +) | 1 and 2 (pair A) |
| 4 | Blue | SDB (inverter send −) | 5 and 6 (pair B) |
| 5 | White/blue | SDA (inverter send +) | 1 and 2 (pair A) |
| 6 | Green | RDB (inverter receive −) | 5 and 6 (pair B) |
| 7 | White/brown | SG (ground) | 7 (bridged with pin 1) |
| 8 | Brown | PU power supply | not connected |

In short: EL6021 points 1 and 2 go to RJ45 pins 3 and 5, points 5 and 6 to pins 4 and 6, points 3 and 7 to pins 1 and 7.

## Inverter parameters

Parameters are set on the inverter's operation panel (`MODE` to reach parameter setting, the dial or UP/DOWN keys to select, `SET` to store). In network operation mode the `PU` and `EXT` LEDs blink.

![FR-CS80 operation panel (Mitsubishi FR-CS80 instruction manual)](assets/operation_panel_mitsubishi.png)

### Communication and operation (both extruders)

| Parameter | Value | Meaning |
|---|---|---|
| `Pr. 78` | 0 | Forward and reverse rotation allowed (required, see *Direction* above) |
| `Pr. 79` | 0 | Operation mode selection |
| `Pr. 117` | 1 | Station number (Modbus slave address) |
| `Pr. 118` | 192 | Communication speed 19200 bps |
| `Pr. 119` | 0 | Stop bit length / data length: 1 stop bit, 8 data bits |
| `Pr. 120` | 2 | Parity check: even |
| `Pr. 121` | 9999 | PU communication retry count |
| `Pr. 122` | 1.0 | Communication check time in s: without communication for this long, the inverter trips (E.PUE) |
| `Pr. 338` | 0 | Operation (start) command source: communication |
| `Pr. 339` | 0 | Speed (frequency) command source: communication |
| `Pr. 340` | 1 | Start up in network operation mode |
| `Pr. 549` | 1 | Protocol: Modbus RTU |
| `Pr. 551` | 9999 | PU mode operation command source: automatic detection |

### Motor constants

| Parameter | Name | Extruder V2 | Extruder V3 |
|---|---|---|---|
| `Pr. 71` | Applied motor | 0 | 0 |
| `Pr. 80` | Motor capacity | 15 (1.5 kW) | 22 (2.2 kW) |
| `Pr. 96` | Auto tuning setting/status | 1 | 1 |
| `Pr. 1` | Maximum frequency | 50 Hz | 50 Hz |
| `Pr. 2` | Minimum frequency | 0 Hz | 0 Hz |
| `Pr. 3` | Base frequency | 50 Hz | 50 Hz |
| `Pr. 9` | Electronic thermal O/L relay (rated motor current, see [Overload protection](#overload-protection)) | 3.30 A | 4.40 A |
| `Pr. 19` | Base frequency voltage | 400 V | 380 V |

The software limits the frequency it commands in pressure regulation to 0–60 Hz; the inverter additionally caps the output at `Pr. 1`.

### PWM frequency (`Pr. 72`)

`Pr. 72` sets how fast the inverter switches its output, in kHz. The factory setting is 2.

| Value | Motor noise | Inverter |
|---|---|---|
| Low (2) | Audible, high-pitched whine | Stays cooler |
| High (8) | Quieter | Heats up more, so its own overload protection (`E.THT`) trips earlier; more electrical interference and leakage current |

Set it to 8 if the whine is a problem. It is a noise setting and doesn't help against motor overload trips (`E.THM`), which depend on the current and `Pr. 9`. Only a qualified electrician may change it, with the motor stopped.

## Overload protection

The inverter protects the motor and itself separately. Both add up heat over time, so a moderate overload trips after a while and a high one quickly.

| Trip | Fault code | Protects | Limit |
|---|---|---|---|
| `E.THM` | H31 | Motor | `Pr. 9`: 3.30 A (Extruder V2), 4.40 A (Extruder V3) |
| `E.THT` | H30 | Inverter | Rated 5.0 A (4.3 A at 50 °C ambient); 150 % for 60 s, 200 % for 0.5 s |

At low speed the motor cools itself less, so `E.THM` trips below `Pr. 9`. Read off the curve in the inverter manual, the limit is about 105 % of `Pr. 9` from 30 Hz and about 86 % at 10 Hz.

### What the UI shows

| Where | What | Source |
|---|---|---|
| **Motor Current** graph | Red dashed line at `Pr. 9`. No line if `Pr. 9` is 0 or hasn't been read. | `inverter.motor_current_limit` |
| Status badge, warning | Motor or inverter is at 85 % of its trip level or more | `inverter.motor_thermal_warning`, `inverter.inverter_thermal_warning` |
| Status badge, warning | Stall prevention is active (150 % of the rated current by default, `Pr. 22`). A slow overload can trip without it. | `inverter.overload_warning` |
| Status badge, error | Cause of the trip with its fault code. Faults take priority over warnings. | `inverter.fault_code` |

The thermal loads are recorded as the measurements `motor.thermal_load` and `motor.inverter_thermal_load`. The message for each fault code is in [inverterFault.ts](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/extruder/inverterFault.ts).

### After an overload trip

1. Find the cause:
   - **Melt too viscous:** the temperature is too low or the extruder wasn't preheated long enough. Raise the temperature or preheat longer.
   - **Screw blocked or hard to turn:** check it for blockage and foreign objects.
   - **Permanently high load, especially at low speed:** reduce the load and keep the motor current below the dashed line.
2. Let the motor cool down. A reset also clears the heat the inverter has added up, so resetting repeatedly without cooling down can overheat the motor.
3. Press **Reset Inverter** in the extruder's **Config** page and start Extrude again.
4. If the motor still doesn't start, restart the machine completely.

## Motor doesn't start

Work through these in order:

1. **Machine mode:** the motor only runs in **Extrude** mode. If the nozzle pressure reaches the pressure limit (default 100 bar, when enabled), the software stops the motor and drops back to **Heat**.
2. **Speed target:** in rpm regulation the inverter gets a new frequency only when the target rpm or the regulation mode changes. Re-enter the target rpm if the motor stays still.
3. **Inverter fault:** if the status badge or the inverter display shows an error, fix the cause, then press **Reset Inverter** in the extruder's **Config** page (or `STOP/RESET` on the inverter). For H30 and H31 see [After an overload trip](#after-an-overload-trip).
4. **Serial settings:** the most common cause is wrong communication parameters on the inverter. Check `Pr. 117`, `Pr. 118`, `Pr. 119`, `Pr. 120`, `Pr. 549` and `Pr. 340` against the table above.
5. **Network mode:** the `PU` and `EXT` LEDs must blink (network operation mode). Otherwise check `Pr. 79` and `Pr. 340`.
6. **Direction:** `Pr. 78` must be 0; with reverse rotation blocked, the screw cannot turn forward.
7. **Wiring:** check the RJ45 cable and the bridges on the EL6021 (see [Wiring](#wiring)), and that the EL6021 is assigned to the extruder (see [Identification](Identification)).

8. **Link stalled:** if the inverter stopped answering (cable unplugged, inverter switched off), the software keeps waiting for the missing reply and does not re-establish the link, so **Reset Inverter** cannot get through either. After fixing the cause, restart QiTech Control; it resets the inverter when the link comes up.

For EtherCAT problems (no terminals found) see [Troubleshooting](Troubleshooting).
