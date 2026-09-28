The QiTech single-screw extruders run four heating zones and a Mitsubishi-driven screw that is regulated either to a target speed or to a target melt pressure.

| | Extruder V2 | Extruder V3 |
|---|---|---|
| Software type | `ExtruderV1` | `ExtruderV2` |
| Vendor / machine ID | 1 (QiTech) / 4 | 1 (QiTech) / 22 |
| Schema | [`extruder_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/extruder_v1.yaml) | [`extruder_v2.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/extruder_v2.yaml) |
| Frontend slug | `extruder2` | `extruder3` |
| Routes | `/_sidebar/machines/extruder2/$serial/` + `control`, `graphs`, `settings`, `presets`, `manual` | same under `extruder3` |
| Default heating algorithm | `pid` | `observer_pi` |
| Operating manual | [Extruder-Manual](Extruder-Manual) | [Extruder-Manual](Extruder-Manual) |

Both types are the same Rust code, `Extruder<VARIANT>` in [`machines/extruder1/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/extruder1). The two schemas are identical apart from their identification; the variants differ only in the hardware layout in [`build.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/build.rs).

## Hardware

EtherCAT roles as the software looks them up (assign them in the setup, see [Identification](Identification#ethercat-terminals)):

| Terminal | Purpose | Role on Extruder V2 | Role on Extruder V3 |
|---|---|---|---|
| EK1100 | EtherCAT bus coupler | 0 | 0 |
| EL1002 | Digital input. Offered for assignment in the UI, not used by the software | 1 | — |
| EL6021 | RS-485 link to the inverter (Modbus RTU) | 2 | 1 |
| EL2004 | Heater relays; channels 1–4 = front, middle, back, nozzle | 3 | 2 |
| EL3021 | Pressure sensor, 4–20 mA = 0–350 bar | 4 | 3 |
| EL3204 | Temperature sensors; channels 1–4 = front, middle, back, nozzle | 5 | 4 |

When the machine is built, DC SYNC0 is enabled on the EL2004, EL3021, EL3204 and EL6021, and the EL6021's serial settings are written (19200 baud, 8E1, half duplex).

| | Extruder V2 | Extruder V3 |
|---|---|---|
| Barrel heaters (front, middle, back) | 700 W each | 900 W each |
| Nozzle heater | 200 W | 150 W |
| Motor | 4-pole | 2-pole |
| Gearbox (motor : screw) | 34 : 1 | 30 : 1 |
| Inverter | Mitsubishi FR-CS80, see [Mitsubishi-Inverter](Mitsubishi-Inverter) | same |

Wiring and first-time setup: [Hardware-Setup](Hardware-Setup).

## How it works

### Heating zone loop

Each of the four zones runs this loop independently.

```mermaid
flowchart TB
    subgraph HW["Hardware"]
        direction LR
        DO["EL2004 relay"]:::hardware
        HB["Heater band"]:::hardware
        TS["Temperature probe"]:::hardware
        TI["EL3204"]:::hardware
        DO --> HB
        HB -- "heat" --> TS
        TS --> TI
    end
    subgraph CTRL["One heating zone"]
        direction LR
        SP["Target temperature"]:::control
        PID["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/mod.rs'>PidBaseline</a><br/>pid"]:::control
        OBS["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/sensor_lag_observer.rs'>SensorLagObserver</a><br/>estimated metal temperature"]:::control
        OPI["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/observer_pi.rs'>ObserverPi</a><br/>observer_pi"]:::control
        TC["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/temperature_controller.rs'>TemperatureController</a><br/>cutout 303 °C<br/>slow PWM 500 ms"]:::control
        SP --> PID
        SP --> OPI
        OBS --> OPI
        PID -- "duty" --> TC
        OPI -- "duty" --> TC
    end
    CTRL -- "relay on / off" --> HW
    HW -- "reading in °C" --> CTRL
    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| TemperatureController | [temperature_controller.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/temperature_controller.rs) |
| PidBaseline, `HeatingStrategy` | [heating/mod.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/mod.rs) |
| ObserverPi | [heating/observer_pi.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/observer_pi.rs) |
| SensorLagObserver | [heating/sensor_lag_observer.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/heating/sensor_lag_observer.rs) |
| Per-zone parameters, strategy selection | [heating_params.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/heating_params.rs) |

### Screw and pressure loop

```mermaid
flowchart TB
    subgraph DRIVE["Drive and sensor"]
        direction LR
        EL6["EL6021"]:::hardware
        CS80["FR-CS80 inverter"]:::hardware
        MOT["Motor, gearbox, screw"]:::hardware
        PS["Pressure sensor on EL3021"]:::hardware
        EL6 --> CS80
        CS80 --> MOT
        MOT -- "melt pressure" --> PS
    end
    subgraph CTRL["Screw controller, one of two regulations"]
        direction LR
        RPM["Target rpm"]:::control
        TR["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/transmission/fixed.rs'>FixedTransmission</a><br/>screw rpm to motor Hz"]:::control
        PSET["Target pressure"]:::control
        PPID["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/clamping_timeagnostic_pid.rs'>Pressure PID</a><br/>adjusts Hz, 0 to 60 Hz"]:::control
        TUNE["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid_autotuner.rs'>PidAutoTuner</a><br/>relay auto-tune"]:::control
        INV["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/mitsubishi_cs80/mod.rs'>MitsubishiCS80</a><br/>Modbus RTU"]:::control
        RPM -- "rpm" --> TR
        TR --> INV
        PSET -- "pressure" --> PPID
        PPID --> INV
        TUNE -- "gains" --> PPID
        TUNE -. "during auto-tune" .-> INV
    end
    CTRL -- "frequency, start, stop" --> DRIVE
    DRIVE -- "pressure in bar" --> CTRL
    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| Screw controller (both regulations, limits, auto-tune driver) | [screw_speed_controller.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/screw_speed_controller.rs) |
| FixedTransmission | [transmission/fixed.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/transmission/fixed.rs) |
| Pressure PID | [clamping_timeagnostic_pid.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/clamping_timeagnostic_pid.rs) |
| PidAutoTuner | [pid_autotuner.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid_autotuner.rs) |
| MitsubishiCS80 | [mitsubishi_cs80/mod.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/mitsubishi_cs80/mod.rs) |

In rpm regulation the transmission converts the target screw rpm into a motor frequency (`f = motor rpm × poles / 120`). In pressure regulation the pressure PID adjusts the commanded frequency directly; the transmission is then only used to report the screw rpm from the inverter's output frequency.

### The act loop

[`act.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/act.rs) runs once per cycle (see [Architecture](Architecture#threads-and-real-time)) in this order:

1. Update the four temperature controllers: back, nozzle, front, middle. Each applies changed gains, reads its EL3204 channel, checks the cutouts, asks its strategy for a duty and switches its EL2004 relay.
2. Update the screw controller: apply changed pressure-PID gains, advance the Modbus exchange with the inverter, publish motor readings and inverter status bits, read the pressure, then enforce the limits and run the rpm, pressure or auto-tune logic.
3. In **Standby**, open all four heater relays.
4. In **Extrude**, if the screw controller has switched the motor off (pressure limit), stop the motor, reset the pressure PID and fall back to **Heat**.
5. Update `power.combined` and integrate it into `energy.total`.

## Controllers

### Heating

| Zone | EL2004 / EL3204 channel | Heater, Extruder V2 | Heater, Extruder V3 | Duty clamp |
|---|---|---|---|---|
| Front | 1 | 700 W | 900 W | 1.0 |
| Middle | 2 | 700 W | 900 W | 1.0 |
| Back | 3 | 700 W | 900 W | 1.0 |
| Nozzle | 4 | 200 W | 150 W | 0.95 |

- **Slow PWM:** a strategy returns a duty between 0 and the zone's clamp. The relay is closed for duty × 500 ms at the start of every 500 ms window.
- **Cutouts:** the relay stays open while the EL3204 reports an error (`heating.<zone>.wiring_error`, temperature shown as 0 °C), while the reading is above 303 °C, and while heating is not allowed (Standby). Targets can be set up to 300 °C; the 3 K gap keeps a zone held at 300 °C from cutting out.
- **Reset:** leaving Heat/Extrude for Standby drops each strategy's integral and observer state, so re-enabling starts fresh.

**Heating algorithm.** `heating.algorithm` selects the control law for all four zones:

| Algorithm | How it works | Default on |
|---|---|---|
| `pid` | `PidBaseline`: PID on the raw reading, with anti-windup (the integral freezes while the output is at 0 or at the clamp) | Extruder V2 |
| `observer_pi` | `ObserverPi`: the `SensorLagObserver` estimates the metal temperature from the lagging probe (reading plus probe time constant × filtered slope, correction capped at ±45 K). A feedforward supplies the steady-state duty, `ff_duty_per_k × (target − 22 °C)`, and a PI on the estimate trims around it. Kd is not used. | Extruder V3 |

The algorithm is a config property on both variants and can be changed at runtime. Changing it swaps the strategy on all zones and resets the zone gains (`pid.temperature.<zone>.*`) and their defaults to the new algorithm's defaults. In the operator UI the selector is on the Extruder V3 settings page (*Show Advanced PID Settings* → *Heating Algorithm*); the Extruder V2 page has no selector, so there it can only be changed through the API.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `heating.algorithm` | `pid` / `observer_pi` | Extruder V2: `pid`, Extruder V3: `observer_pi` | Control law of all four zones |
| `heating.<zone>.target_temperature` | °C | 0 | 0 to 300 |
| `heating.nozzle.target_enabled` | bool | `true` | UI flag: show the nozzle target setter. The control loop ignores it. |
| `pid.temperature.<zone>.kp` / `ki` / `kd` | — | `pid`: 0.16 / 0 / 0.008 for every zone; `observer_pi`: see below | Gains of the zone's outer loop. A change resets the loop's integral. |

`observer_pi` defaults per zone (only kp and ki are config properties; the rest are fixed in [`heating_params.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/heating_params.rs)):

| Zone | kp | ki | Filter time constant | Probe time constant | Feedforward duty per K |
|---|---|---|---|---|---|
| Front | 0.1111 | 0.000537 | 17.1 s | 90.4 s | 0.00046 |
| Middle | 0.0735 | 0 | 18.3 s | 128.4 s | 0.00016 |
| Back | 0.1101 | 0.000357 | 19.4 s | 109.7 s | 0.00061 |
| Nozzle | 0.3231 | 0.001637 | 20.4 s | 90.4 s | 0.00244 |

### Screw speed and pressure

| Regulation | What the software does |
|---|---|
| `rpm` (default) | Converts `screw.target_rpm` through the gearbox and motor poles into a frequency and writes it to the inverter. It writes only when the target rpm or the regulation changes. |
| `pressure` | Every cycle the pressure PID adds `(kp·e + ki·∫e + kd·de/dt) × dt` to the commanded frequency, with `e` = target − measured pressure in bar, and clamps the result to 0–60 Hz. Switching to pressure starts from the inverter's current output frequency; changing the target pressure resets the PID. The motor is stopped whenever the machine is not extruding. |

- **Motor on/off:** entering Extrude sends the run command in `screw.direction`; leaving Extrude sends stop. Changing the direction while the motor runs sends the new direction immediately. The gearbox inverts the rotation (details on [Mitsubishi-Inverter](Mitsubishi-Inverter)).
- **Pressure measurement:** EL3021 channel 1, 4–20 mA mapped linearly to 0–350 bar. A read error sets `pressure.wiring_error` and reports 0 bar.
- **Pressure limit:** at or above `pressure.limit` (when `pressure.limit_enabled`), the motor is switched off and the machine drops from Extrude to Heat.
- **Screw rpm** (`motor.rpm`) is derived from the inverter's output frequency, the motor poles and the gearbox; there is no encoder.

**Pressure PID auto-tune** (`pressure.autotune.start`, allowed only in Extrude mode with pressure regulation):

1. The tuner switches the frequency between the current output frequency ± `frequency_step` (clamped to 0–60 Hz), flipping whenever the pressure crosses `target_pressure ± tune_delta`.
2. After 20 pressure peaks it computes the ultimate gain `Ku = 4 × frequency swing / (π × pressure amplitude)` and the period `Tu`, and derives `kp = 0.25 Ku`, `ki = kp / Tu`, `kd = kp × Tu / 8`.
3. On success the gains are written to `pid.pressure.*` and published in `pressure.autotune.result.*`. The run fails if it takes longer than 30 s or when `pressure.autotune.stop` is sent.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `screw.regulation` | `rpm` / `pressure` | `rpm` | What the screw is regulated to |
| `screw.direction` | `forward` / `reverse` | `forward` | Screw rotation direction |
| `screw.target_rpm` | rpm | 0 | Minimum 0. The UI allows up to 44 rpm (Extruder V2) or 100 rpm (Extruder V3). |
| `screw.target_pressure` | bar | 0 | Minimum 0; also the setpoint of an auto-tune run. The UI allows up to 270 bar. |
| `pressure.limit` | bar | 100 | Motor cutoff pressure. The UI allows up to 350 bar. |
| `pressure.limit_enabled` | bool | `true` | Enables the pressure limit |
| `pid.pressure.kp` / `ki` / `kd` | — | 0.01 / 0 / 0.02 | Pressure PID gains (Hz per bar and second). Overwritten by a successful auto-tune. |
| `pressure.autotune.tune_delta` | bar | 0.5 | Pressure band of the auto-tune relay |
| `pressure.autotune.frequency_step` | Hz | 5 | Frequency step of the auto-tune relay |

### Inverter communication

The screw controller talks to the Mitsubishi FR-CS80 over Modbus RTU (slave 1, 19200 baud, 8E1) through the EL6021, using QiTech Control's own RTU framing in [`modbus/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/modbus). Every cycle it polls the inverter status and the output frequency, current and voltage; start, stop, frequency and reset are sent by priority. Registers, required inverter parameters and wiring: [Mitsubishi-Inverter](Mitsubishi-Inverter).

### Power and energy

| Measurement | Unit | How it is computed |
|---|---|---|
| `heating.<zone>.power` | W | Current duty × rated heater power of the zone (not measured) |
| `motor.power` | W | Output voltage × output current reported by the inverter |
| `power.combined` | W | Motor power plus the four zone powers |
| `energy.total` | kWh | `power.combined` integrated over time since the machine was built |

## States and modes

```mermaid
stateDiagram-v2
    [*] --> Standby
    Standby --> Heat: mode.heat
    Standby --> Extrude: mode.extrude
    Heat --> Extrude: mode.extrude
    Heat --> Standby: mode.standby
    Extrude --> Heat: mode.heat
    Extrude --> Heat: pressure limit reached
    Extrude --> Standby: mode.standby
```

| Mode | Heating | Motor |
|---|---|---|
| Standby (default) | Relays open, strategies reset | Off |
| Heat | Zones regulate to their targets | Off |
| Extrude | Zones regulate to their targets | On, in rpm or pressure regulation |

Every transition except Standby → Heat resets the pressure PID. Entering Extrude from Standby also enables heating. The observer in `observer_pi` works on the sensor reading; the target feeds the PID or the feedforward.

Pressure auto-tune:

```mermaid
stateDiagram-v2
    [*] --> not_started
    not_started --> running: pressure.autotune.start
    running --> completed: 20 peaks recorded
    running --> failed: timeout 30 s or pressure.autotune.stop
    completed --> not_started: gains applied
    failed --> not_started
```

## API

The extruders use the generic machine API (see [API](API)). All resources, from the schema:

| Kind | Paths |
|---|---|
| Config | `screw.direction`, `screw.regulation`, `screw.target_rpm`, `screw.target_pressure`, `pressure.limit`, `pressure.limit_enabled`, `pressure.autotune.tune_delta`, `pressure.autotune.frequency_step`, `heating.algorithm`, `heating.<zone>.target_temperature`, `heating.nozzle.target_enabled`, `pid.pressure.{kp,ki,kd}`, `pid.temperature.<zone>.{kp,ki,kd}` |
| State | `mode` (`standby` / `heat` / `extrude`), `pressure.wiring_error`, `pressure.autotune.state`, `pressure.autotune.result.{kp,ki,kd}` (null until a run completes), `heating.<zone>.wiring_error`, `inverter.*` (nine status bits, see [Mitsubishi-Inverter](Mitsubishi-Inverter)) |
| Measurements | `motor.{rpm,frequency,voltage,current,power}`, `pressure.value`, `pressure.autotune_progress` (%), `heating.<zone>.{temperature,power}`, `power.combined`, `energy.total` |
| Commands | `mode.standby`, `mode.heat`, `mode.extrude`, `inverter.reset`, `pressure.autotune.start`, `pressure.autotune.stop` |

`<zone>` is `nozzle`, `front`, `middle` or `back`.

**Legacy adapter.** The operator UI still speaks the pre-4.0 protocol. [`api/legacy/adapter/extruder_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/extruder_v1.rs) serves both variants: it turns the frontend's mutations into config writes and commands, and builds the Socket.IO `StateEvent` and `LiveValuesEvent` (see [API](API#socketio)). An event is withheld until every property it needs is registered, because a partial payload would fail the frontend's zod parse.

| Frontend mutation | Backend request |
|---|---|
| `SetExtruderMode` | command `mode.standby` / `mode.heat` / `mode.extrude` |
| `SetInverterRotationDirection`, `SetInverterRegulation` | `screw.direction`, `screw.regulation` |
| `SetInverterTargetRpm`, `SetInverterTargetPressure` | `screw.target_rpm`, `screw.target_pressure` |
| `SetNozzleHeatingTemperature`, `SetFrontHeatingTargetTemperature`, `SetMiddleHeatingTemperature`, `SetBackHeatingTargetTemperature` | `heating.<zone>.target_temperature` |
| `SetExtruderPressureLimit`, `SetExtruderPressureLimitIsEnabled` | `pressure.limit`, `pressure.limit_enabled` |
| `SetNozzleTemperatureTargetEnabled` | `heating.nozzle.target_enabled` |
| `SetHeatingAlgorithm` | `heating.algorithm` |
| `SetPressurePidSettings`, `SetTemperaturePidSettings` | three gain writes to `pid.pressure.*` or `pid.temperature.<zone>.*` |
| `StartPressurePidAutoTune` | `pressure.autotune.tune_delta` and `frequency_step`, then command `pressure.autotune.start` |
| `StopPressurePidAutoTune`, `ResetInverter` | commands `pressure.autotune.stop`, `inverter.reset` |

The adapter's unit tests pin the frontend contract: the state and live-values payloads are checked against the frontend's zod schemas (`extruder2Namespace.ts`), every emitted command must exist in the schema, and both variants must expose the same paths.

## Limitations and troubleshooting

- **Values start at their defaults.** The backend does not store config values: after a restart all targets are 0, regulation is `rpm`, and the heating algorithm and gains are back at the variant's defaults. Use [Presets](Presets) to restore a setup.
- **Zone does not heat:** check `heating.<zone>.wiring_error` (sensor error, temperature shows 0 °C), whether the zone is above 303 °C, and whether the machine is in Heat or Extrude.
- **Motor stops and the mode drops to Heat:** the pressure limit was reached.
- **Pressure sensor fault:** a read error reports 0 bar, so the pressure limit cannot trip. Watch `pressure.wiring_error`.
- **Auto-tune does not start:** it needs Extrude mode and pressure regulation. It must record 20 peaks within 30 s, otherwise it fails.
- **Motor power** is voltage × current as reported by the inverter, an approximation rather than a measured active power.
- **Motor doesn't start:** see [Mitsubishi-Inverter](Mitsubishi-Inverter#motor-doesnt-start).
- EtherCAT problems (terminals missing): [Troubleshooting](Troubleshooting).

## Source map

| Component | Code |
|---|---|
| Machine type, modes, zones, commands | [extruder1/mod.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/mod.rs) |
| Hardware layout per variant, config defaults | [extruder1/build.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/build.rs) |
| Act loop | [extruder1/act.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/act.rs) |
| Heating zone | [temperature_controller.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/temperature_controller.rs) |
| Heating parameters | [heating_params.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/heating_params.rs) |
| Screw, pressure, auto-tune | [screw_speed_controller.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/screw_speed_controller.rs) |
| Inverter driver | [mitsubishi_cs80/mod.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/extruder1/mitsubishi_cs80/mod.rs) |
| Heating strategies | [controllers/heating/](https://github.com/qitechgmbh/control/tree/master/qitech_control_core/src/controllers/heating) |
| PID controllers, auto-tuner | [controllers/](https://github.com/qitechgmbh/control/tree/master/qitech_control_core/src/controllers) |
| Transmission | [transmission/](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/transmission) |
| Modbus RTU over EL6021 | [modbus/](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/modbus) |
| Schemas | [extruder_v1.yaml](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/extruder_v1.yaml), [extruder_v2.yaml](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/extruder_v2.yaml) |
| Legacy adapter | [extruder_v1.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/extruder_v1.rs) |
| Frontend (Extruder V2, Extruder V3) | [extruder2/](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/extruder/extruder2), [extruder3/](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/extruder/extruder3) |
| Machine properties, routes | [properties.ts](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts), [routes.tsx](https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx) |
