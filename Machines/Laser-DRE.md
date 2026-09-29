The Laser DRE is QiTech's two-axis laser diameter gauge; QiTech Control runs it as the machine **Laser V1** over Modbus RTU on a USB serial port.

| | |
|---|---|
| UI name | Laser V1 |
| Backend type | `LaserV1` ([`qitech_control/src/machines/laser_v1.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/machines/laser_v1.rs)) |
| Schema | [`qitech_control/schemas/laser_v1.yaml`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/schemas/laser_v1.yaml) |
| Vendor / machine ID | 1 (QiTech) / 6 |
| Frontend slug | `laser1` ([`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/jse-control-v2/electron/src/machines/properties.ts)) |
| Route | `/_sidebar/machines/laser1/$serial` with the tabs Control, Graphs, Config, Manual and Presets |
| Driver | `LaserDevice` in qitech_lib ([`modbus/src/devices/qitech_laser`](https://github.com/qitechgmbh/qitech_lib/blob/main/modbus/src/devices/qitech_laser/mod.rs)) |

## Specifications

| | |
|---|---|
| Interface | USB serial |
| Protocol | Modbus RTU, the laser is the slave |
| Serial settings | 38400 baud, 8 data bits, no parity, 1 stop bit (8N1) |
| Slave address | 1 |
| Axes | 2 (X and Y) |
| Measurement rate | 320 measurements per second (manufacturer specification) |

## Device settings

The laser has a small display for its own settings:

- **Unit**: millimetres or inches. QiTech Control expects **millimetres**.
- **Alarm**: the laser can beep when the diameter is out of tolerance. The laser's own tolerance is separate from the tolerance set in QiTech Control, so the two can differ.
- **Communication**:
  - *Set UART*: 8N1 and 38400 baud. These are the settings the driver uses.
  - *Set Protocol*: Modbus RTU.
  - *Set Slave Address*: 1. If you change it, enter the same value as the slave ID when you assign the port (see below).
- **Calibration**: with the 4 mm and 8 mm reference rods.

## Connecting the laser

The laser isn't detected automatically. You bind its USB serial port to a Laser V1 machine once on the Setup page; the backend reads this binding at startup. For the general mechanism, see [Identification](Identification#modbus-devices).

1. Plug the laser's USB serial adapter into the control PC.
2. Open **Setup → Modbus**. The *USB Serial Ports* table lists every port with its USB description, `VID:PID` and USB serial number. If the port is missing, click **Rescan ports**.
3. Click **Assign** in the laser's row. In the *Machine Assignment* dialog:
   - *Maschine*: select **Laser V1**.
   - *Serial*: the serial number of this laser (a number up to 65534). It identifies the machine in the UI and in the API.
   - *Modbus Slave ID*: the laser's slave address (default 1, allowed 1–254).
4. Click **Apply & restart**. This saves the assignment and restarts the backend. Alternatively, click **Save** and restart later with **Setup → Troubleshoot → Restart Backend Process**.
5. After the restart, the laser appears as *Laser V1* in the machine list.

To remove a binding, open the dialog again, click **Unassign**, and restart the backend.

### Where the assignment is stored

The backend writes the assignments to `$STATE_DIRECTORY/modbus_assignments.json` ([`assignments.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/modbus/assignments.rs)). On the QiTech NixOS image that's `/var/lib/qitech/modbus_assignments.json`. Without `STATE_DIRECTORY` (development), the backend falls back to `$XDG_STATE_HOME`, then `$HOME`, then the working directory.

```json
[
  {
    "port": "pci-0000:00:14.0-usb-0:1:1.0-port0",
    "machine": { "machine": { "vendor_id": 1, "machine_id": 6 }, "serial": 1 },
    "slave_id": 1
  }
]
```

- `port` is the port's name under `/dev/serial/by-path`. It depends on the physical USB socket, not on the adapter, so it survives replugging into the same socket. Plugged into another socket, the adapter gets a new name and has to be assigned again.
- Assigning a port that already has an entry replaces it. The file is written to a temporary file first and then renamed, so a crash can't truncate it. A missing or unreadable file counts as "nothing assigned".
- An assigned port that is currently unplugged stays in the table as *Not plugged in*, so you can still reassign or unassign it.

### Why a restart is needed

The backend reads the assignments only once, at startup ([`main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs)). For every Laser V1 entry it registers a `LaserDevice` on that port with the stored slave ID and the default serial settings. The runtime then looks the port name up in `/dev/serial/by-path`: if the adapter isn't plugged in at that moment, no Laser V1 machine is created. Saving or removing an assignment therefore has no effect until the next backend start.

```mermaid
flowchart LR
    UI["<a href='https://github.com/qitechgmbh/control/blob/jse-control-v2/electron/src/setup/ModbusPage.tsx'>Setup, Modbus page</a>"]:::frontend
    API["<a href='https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/api/legacy/v1/modbus.rs'>REST API</a>"]:::control
    File["<a href='https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/modbus/assignments.rs'>modbus_assignments.json</a>"]:::control
    Main["<a href='https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs'>Backend startup</a>"]:::control
    RT["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime'>Runtime</a><br/>builds the LaserV1 machine"]:::framework
    Laser["<a href='https://github.com/qitechgmbh/qitech_lib/blob/main/modbus/src/devices/qitech_laser/mod.rs'>LaserDevice</a>"]:::lib
    UI -- "1. POST write_modbus_device_assignment" --> API
    API -- "2. write port, machine, slave ID" --> File
    API -. "new port list" .-> UI
    File -- "3. read at the next backend start" --> Main
    Main -- "4. register a Laser V1 device per port" --> RT
    RT -- "5. resolve in /dev/serial/by-path,<br/>open 38400 8N1" --> Laser
    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

## What the software computes

`LaserV1` ([`laser_v1.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/machines/laser_v1.rs)) does this every cycle:

1. **Polling.** It asks the laser for a new reading at most every 6 ms, and only once the previous request has been answered. Each request reads three input registers from address `0x0E`: diameter, X and Y, in µm. The values are converted to mm.
2. **Roundness.** `roundness = min(X, Y) / max(X, Y)`, a ratio from 0 to 1 (the Control tab shows it in %). It's 0 when both axes read 0, and empty when only one of them is 0 or an axis is missing.
3. **In tolerance.** `in_tolerance` is true while `target − lower < diameter < target + upper`.
4. **Out of tolerance.** When `in_tolerance` changes from true to false, the machine emits the `out_of_tolerance` event.

### Communication errors

The driver waits up to 2 s for each response. On a serial I/O error it reopens the port and retries the request once.

- A serial I/O error that remains after the retry stops the machine at once (*Physical hardware I/O broke.*).
- Other errors, such as timeouts or Modbus exceptions, are counted. Three in a row (about 6 s of silence) stop the machine (*Laser stopped responding after 3 consecutive failed requests.*).

A stopped machine is removed from the runtime and disappears from the UI. It only comes back after a backend restart.

## Configuration

| Parameter | Config path | Unit | Default | Range | UI |
|---|---|---|---|---|---|
| Target diameter | `diameter.target` | mm | 1.75 | 0–5 | Control tab, *Set Target Diameter* |
| Lower tolerance | `diameter.tolerance.lower` | mm | 0.05 | ≥ 0 | Control tab, *Set Lower Tolerance* (the UI limits it to 1 mm and to the target) |
| Upper tolerance | `diameter.tolerance.upper` | mm | 0.05 | 0–1 | Control tab, *Set Higher Tolerance* |
| Global warning | `global_warning` | – | on | – | Config tab, *Global Warning* |

The backend doesn't evaluate `global_warning`; it only stores it. The frontend uses it: while it's on, every state update with `in_tolerance` false shows an app-wide toast *Laser diameter is out of tolerance* that stays until dismissed. The frontend watches the first laser it finds.

Setting a target below the current lower tolerance also lowers the lower tolerance to the new target. Config values are held in memory, so they're back to their defaults after a backend restart.

## Use with the winder

A winder can use the laser to adapt its puller speed to the measured diameter. In the winder's *Adaptive Speed* settings, select the laser as *Reference Machine*; only Laser V1 machines are offered. The winder then subscribes to the laser's `diameter` measurement and `diameter.target` config. With the puller's *Adaptive* speed algorithm, it nudges the puller faster when the filament is too thick and slower when it's too thin. See [Winder](Winder) for the parameters.
