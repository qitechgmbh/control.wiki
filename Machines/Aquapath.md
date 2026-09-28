The Aquapath V1 keeps two independent water reservoirs (left and right) at a target temperature, each with its own pump, heating element, fan cooler and AS006 flow/temperature probe.

| | |
|---|---|
| UI name | Aquapath V1 |
| Backend type | `AquapathV1` ([`qitech_control/src/machines/aquapath/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/aquapath)) |
| Schema | [`qitech_control/schemas/aquapath_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/aquapath_v1.yaml) |
| Vendor / machine ID | 1 (QiTech) / 9 |
| Frontend slug | `aquapath1` ([`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts)) |
| Route | `/_sidebar/machines/aquapath1/$serial` with the tabs Control, Graph and Config ([`electron/src/routes/routes.tsx`](https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx)) |

In the tables below, `<side>` stands for `left` or `right`: every reservoir setting exists once per side.

## Hardware

One EtherCAT stack, identified as described in [Identification](Identification#ethercat-terminals). Wiring and the general setup are in [Hardware-Setup](Hardware-Setup).

| Role | Terminal | Channels | Purpose |
|---|---|---|---|
| 0 | EK1100 | – | EtherCAT bus coupler |
| 1 | EL2008 (8 × 24 V digital out) | DO1 left pump, DO2 left heating relay, DO4 left cooling relay, DO5 right pump, DO6 right heating relay, DO8 right cooling relay | Pump and relay outputs. DO3 and DO7 are unused. |
| 2 | EL4002 (2 × 0–10 V analog out) | AO1 left fan, AO2 right fan | Fan speed setpoint |
| 3 | EL3024 (4 × 4–20 mA analog in) | AI1 left flow, AI2 left temperature, AI3 right flow, AI4 right temperature | AS006 flow/temperature probes |

The Setup UI accepts these revisions for the roles: EK1100 `0x120000`, EL2008 `0x110000` or `0x120000`, EL4002 `0x140000`, EL3024 `0x130000`. The machine enables distributed-clock SYNC0 on the EL2008 and the EL3024; if that fails, the build fails with `Failed to set sync0 for el2008` (or `el3024`).

The AS006 converts 4–20 mA like this ([`as006.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/io/as006.rs)):

| Signal | Formula | Range |
|---|---|---|
| Flow | Q [l/min] = 0.938 × (I [mA] − 4) | 0 l/min at 4 mA, 15 l/min at 20 mA |
| Temperature | T [°C] = 9.375 × (I [mA] − 4) − 25 | −25 °C at 4 mA, 125 °C at 20 mA |

A wiring error reported by the EL3024, or a reading that can't be converted, is read as 0 (0 l/min, 0 °C).

The fan output writes one tenth of the requested fan value to the EL4002, so a fan value of 100 (the maximum) is 10 V.

## How it works

Each reservoir runs the same controller. The rule it exists to enforce: **never heat without proven flow**, and keep the water moving until the heat has been carried away.

```mermaid
flowchart LR
  TS["AS006 temperature<br/>EL3024"]:::hardware
  D["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/mod.rs'>Demand</a><br/>error =<br/>target - actual"]:::control
  PID["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid.rs'>PID controller</a>"]:::control
  H["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/heater.rs'>Heater</a><br/>duty in a<br/>12 s PWM window"]:::control
  C["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/cooling.rs'>Cooling</a><br/>fan ramp<br/>Low, Ramp, Max"]:::control
  FS["AS006 flow<br/>EL3024"]:::hardware
  P["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/pump.rs'>Pump controller</a><br/>priming, low-flow trip,<br/>after-run"]:::control
  PR["Pump relay<br/>EL2008"]:::hardware
  F1["Flow present<br/>at least 0.2 l/min,<br/>pump on"]:::control
  F2["Flow proven<br/>present for the<br/>settle duration"]:::control
  DR["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/io.rs'>Dwell relays</a><br/>5 s minimum<br/>on and off"]:::control
  HR["Heating relay<br/>EL2008"]:::hardware
  CR["Cooling relay EL2008<br/>fan speed EL4002"]:::hardware

  TS --> D
  D -- "Heat" --> H
  D -- "Cool" --> C
  PID --> H
  FS --> P
  P --> PR
  P --> F1
  P --> F2
  F2 -- "allows heating" --> H
  F1 -- "allows cooling" --> C
  H --> DR
  C --> DR
  DR --> HR
  DR --> CR

  classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
  classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
  classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
  classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| Pump controller | [`controller/pump.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/pump.rs) |
| Demand, interlocks, hard limits | [`controller/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/mod.rs) |
| PID controller | [`qitech_control_core/src/controllers/pid.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid.rs) |
| Heater | [`controller/heater.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/heater.rs) |
| Cooling | [`controller/cooling.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/cooling.rs) |
| Dwell relays, fan output, AS006 inputs | [`controller/io.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/io.rs) |
| AS006 conversion | [`ethercat_hal/src/io/as006.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/io/as006.rs) |

### The act loop

The runtime calls `AquapathV1::act` every cycle ([`act.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/act.rs); see [Architecture](Architecture#threads-and-real-time)). One call does this:

1. For the left, then the right reservoir, `Controller::update`:
   1. Checks whether the heater is on or was on within the settle duration ("recently active"). The pump needs this before it acts on a stop request.
   2. Updates the pump: reads the flow, checks the low-flow trip, starts or clears the after-run, switches the pump relay, and starts or clears the "flow proven" timer.
   3. Reads the temperature and enforces the hard limits: below 10 °C the cooling is cut, above 80 °C the heater is cut.
   4. Advances the PID and the PWM window. This runs every cycle, whatever the demand.
   5. Applies the flow interlock: if heating isn't allowed or the flow isn't proven, the heater is cut immediately, ignoring the relay dwell.
   6. Acts on the demand: **Heat** requests cooling off and drives the heater; **Cool** requests the heater off and drives the fan (only with flow present); **Hold** requests both off and resets the PID.
2. Sends every pending notice (control reset, low-flow pump stop) as a `notice_event`.
3. Publishes the measurements and state of both reservoirs, then `mode_state.mode`.

## Controllers

Defaults marked *fixed* are constants in [`controller/config.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/config.rs) and can't be changed at runtime. The other parameters are config properties (see [API](#api)). Config writes outside the listed range are rejected; the controller additionally clamps some values, as noted.

### Reservoir controller

`Controller` ([`controller/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/mod.rs)) computes the error `target − actual` and picks the demand:

- **Heat** if the error is above the heating tolerance,
- **Cool** if the water is warmer than target plus the cooling tolerance,
- **Hold** otherwise (deadband).

The minimum settable target is the ambient calibration, limited to 10–80 °C: the loop can't cool below ambient. Changing the ambient calibration raises any target below the new minimum.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| Target temperature<br/>`<side>_target_temperature` | °C | 25 | Control tab, *Set Target Temperature*. Config accepts 0–80; the controller clamps the value to the minimum settable target…80 °C. |
| Ambient temperature calibration<br/>`ambient_temperature_calibration` | °C | 22 | Config tab, *Ambient Calibration*. Shared by both sides, clamped to 10–80 °C (the UI offers 10–40). *Use Current Sensor Temp* takes the lower of the two reservoir temperatures and is only enabled below 30 °C. |
| Heating tolerance<br/>`<side>_tolerance_config.heating` | °C | 0.4 | Heat when the water is more than this below target. Clamped to 0–10. |
| Cooling tolerance<br/>`<side>_tolerance_config.cooling` | °C | 0.8 | Cool when the water is more than this above target. Clamped to 0–10. |
| Minimum temperature | °C | 10 | *Fixed.* Below it, running cooling is cut. Also the lower limit of the settable target. |
| Maximum temperature | °C | 80 | *Fixed.* Above it, a running heater is cut. Also the upper limit of the target. |

Writing a target temperature, a tolerance or a PID gain resets that side's PID state and PWM window and queues a *Thermal Control Reset* notice.

### Heater

`HeaterController` ([`controller/heater.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/heater.rs)) drives the heating relay:

- The PID ([`pid.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid.rs), plain `update` without anti-windup) turns the error into a duty cycle, clamped to 0–1.
- The heater is on for `duty × 12 s` at the start of each 12 s PWM window.
- If the error is 4 °C or more, the heater skips the duty cycle and runs continuously.
- In the deadband the heater is switched off and the PID is reset, so the integral can't wind up.
- The heater only runs with proven flow (see [Pump](#pump)); losing it cuts the heater in the same cycle.
- Power is reported as 700 W while the relay is closed, 0 W otherwise. The energy is integrated in Wh (`<side>_total_energy`); the Control tab shows the sum of both sides in kWh. Both reset when the backend restarts.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| Kp<br/>`<side>_pid_config.kp` | – | 0.16 | Proportional gain (duty per °C of error). Clamped to 0–5. |
| Ki<br/>`<side>_pid_config.ki` | – | 0.02 | Integral gain. Clamped to 0–5. |
| Kd<br/>`<side>_pid_config.kd` | – | 0.0 | Derivative gain. Clamped to 0–5. |
| PWM period | s | 12 | *Fixed.* Length of the duty-cycle window. |
| Full-power error | °C | 4 | *Fixed.* From this error on, the heater runs continuously. |
| Heating element power | W | 700 | *Fixed.* Nominal power used for the power and energy values; not measured. |

The *Reset to Default* buttons on the Config tab write 0.16 / 0.02 / 0.0 for the PID and 0.4 / 0.8 for the tolerances.

### Cooling

`CoolingController` ([`controller/cooling.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/cooling.rs)) switches the cooling relay and sets the fan speed. It only runs when the demand is Cool, the machine is in Auto and flow is present (at least 0.2 l/min with the pump on). The fan is only driven once the relay has really closed; the relay dwell can delay that.

The fan speed follows how far the water is above target (`actual − target`):

| Offset | Mode | Fan speed |
|---|---|---|
| below 2 °C | Low | Linear from the minimum fan speed (20) at 0.8 °C to 60 % of max at 2 °C |
| 2–4 °C | Ramp | Linear from 60 % to 100 % of max |
| 4 °C or more | Max | 100 % of max |

When cooling stops, the fan is set to 0 and the mode becomes empty (`null`).

| Parameter | Unit | Default | Description |
|---|---|---|---|
| Max revolution speed<br/>`<side>_fan_max_revolutions` | % | 100 | Config tab. Upper limit of the fan ramp, 0–100 (100 = 10 V at the EL4002). The Control tab shows the fan speed as a percentage of this value. |
| Ramp start | °C | 0.8 | *Fixed.* Offset at which the Low segment starts from the minimum speed. It doesn't follow the configurable cooling tolerance. |
| Near band | °C | 2 | *Fixed.* End of the Low segment. |
| Full band | °C | 4 | *Fixed.* From here on, the fan runs at max. |
| Minimum fan speed | % | 20 | *Fixed.* Start of the Low segment (limited to the max). |

### Pump

`PumpController` ([`controller/pump.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/pump.rs)) owns the pump relay, the flow probe and the flow timers:

- **Request**: the Control tab's *Pump* switch sends `pump.start_<side>_pump` or `pump.stop_<side>_pump`. A change of the request resets the PID and PWM window.
- **Permission**: the relay only closes when the pump is allowed. Entering Auto grants the permission; nothing withdraws it again.
- **Priming**: the low-flow trip is armed 15 s after the pump relay closes.
- **Low-flow trip**: if the flow then stays below 0.2 l/min for 5 s, the pump request is cleared (the switch falls back to Off) and a *Pump Turned Off* notice is queued.
- **Flow proven**: once the flow is at least 0.2 l/min with the pump on, a timer starts. After the settle duration the flow counts as proven and the heater may run. Until then `<side>_heating_startup_wait_active` is true while the loop wants heat, and the Control tab shows *Thermal Delay* with the remaining time.
- **After-run**: if the pump request is withdrawn (pump Off, or Standby) while the heater is on or was on within the settle duration, the pump keeps running for the settle duration (`<side>_pump_cooldown_active`, `<side>_pump_cooldown_remaining`).

| Parameter | Unit | Default | Description |
|---|---|---|---|
| Thermal safety delay<br/>`<side>_thermal_flow_settle_duration` | s | 10 | Config tab, *Thermal Safety Delay*. How long flow must be present before heating, and how long the pump runs on after heating. 0–30. Only applied when written in Standby. The controller starts with 10 s; the config property itself defaults to 0 until it's written. The Config tab shows the value in effect. |
| Pump cooldown min temperature<br/>`<side>_pump_cooldown_min_temperature` | °C | 45 | Config tab. 10–80, only applied when written in Standby. The controller starts with 45 °C; the config property defaults to 32. The value is stored and published, but the control loop doesn't evaluate it. |
| Minimum flow for thermal interlocks | l/min | 0.2 | *Fixed.* Less flow counts as no flow. |
| Pump startup grace period | s | 15 | *Fixed.* Priming time before the low-flow trip is armed. |
| Low-flow grace period | s | 5 | *Fixed.* How long the flow may stay too low before the pump is stopped. |

### Dwell relays and I/O

[`controller/io.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/io.rs) wraps the terminals:

- `Relay`: one EL2008 output that remembers its last command. The pump uses a plain relay.
- `DwellRelay`: the heating and cooling relays. After a switch, the relay holds its state for a minimum time, so the contacts don't chatter. Safety cut-offs (flow interlock, hard limits, Standby) use `force_off`, which ignores the dwell.
- `FanOutput`: writes the fan value ÷ 10 to the EL4002.
- `FlowSensor` and `TemperatureSensor`: one AS006 channel each on the EL3024; errors read as 0.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| Relay minimum on time | s | 5 | *Fixed.* A closed heating or cooling relay stays closed at least this long (except for safety cut-offs). |
| Relay minimum off time | s | 5 | *Fixed.* An open relay stays open at least this long. |

### Timers

`Timer` ([`controller/timing.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/controller/timing.rs)) is a restartable one-shot timer. The durations are passed in on every call, so settings changed at runtime apply immediately.

| Timer | Owner | Starts | Used for |
|---|---|---|---|
| `running_since` | Pump | Pump relay closes | 15 s priming before the low-flow trip |
| `low_flow_since` | Pump | Flow drops below 0.2 l/min after priming | 5 s low-flow grace period |
| `flow_valid_since` | Pump | Flow present with the pump on | Flow proven after the settle duration |
| `cooldown` | Pump | Request withdrawn while the heater is recently active | After-run for the settle duration |
| `last_active` | Heater | Every cycle the heater is on | "Recently active" check for the after-run |

## States and modes

The machine has two modes (`AquapathV1Mode`), switched by commands. It starts in Standby after every backend start.

| Mode | Effect on both reservoirs |
|---|---|
| Standby | Cooling is cut and disallowed, heating is disallowed, the pump request is cleared (an after-run may follow). Thermal safety settings can be changed. |
| Auto | Heating, cooling and the pump are allowed. The pump still has to be switched on per side. |

Within Auto, each reservoir moves between the demand states. The heating and cooling actuators only follow when the flow conditions are met.

```mermaid
stateDiagram-v2
  [*] --> Standby
  Standby --> Auto: state.set_auto
  Auto --> Standby: state.set_standby
  state Auto {
    [*] --> Hold
    Hold --> Heat: below target minus heating tolerance
    Hold --> Cool: above target plus cooling tolerance
    Heat --> Hold: within both tolerances
    Cool --> Hold: within both tolerances
    Heat --> Cool: above target plus cooling tolerance
    Cool --> Heat: below target minus heating tolerance
  }
```

The pump and flow states of one reservoir:

```mermaid
stateDiagram-v2
  state "No flow" as NoFlow
  state "Flow settling" as Settling
  state "Flow proven" as Proven
  state "After-run" as AfterRun
  [*] --> Off
  Off --> Running: pump On and pump allowed
  state Running {
    [*] --> NoFlow
    NoFlow --> Settling: flow at least 0.2 l/min
    Settling --> Proven: flow held for the settle duration
    Settling --> NoFlow: flow lost
    Proven --> NoFlow: flow lost
  }
  Running --> AfterRun: request withdrawn, heater recently active
  Running --> Off: request withdrawn, heater not recently active
  AfterRun --> Off: settle duration elapsed
  AfterRun --> Running: pump On again
```

The request is withdrawn by *Pump Off*, by Standby, or by the low-flow trip (no flow for 5 s once the first 15 s after start have passed). Heating is only possible in *Flow proven*; cooling in *Flow settling* and *Flow proven*.

The cooling mode (`<side>_cooling_mode`) is `Low`, `Ramp`, `Max`, or `null` while the fan is off.

## API

The machine is controlled through the generic mechanism described in [API](API). The resources come from the schema; the frontend talks to them through the aquapath legacy adapter ([`aquapath_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/aquapath_v1.rs)).

### Schema resources

| Kind | Path | Type | Notes |
|---|---|---|---|
| Config | `<side>_target_temperature` | float, °C | Default 25, 0–80 |
| Config | `ambient_temperature_calibration` | float, °C | Default 22 |
| Config | `<side>_fan_max_revolutions` | float, % | Default 100, 0–100 |
| Config | `<side>_tolerance_config.heating` / `.cooling` | float, °C | Defaults 0.4 / 0.8 |
| Config | `<side>_pid_config.kp` / `.ki` / `.kd` | float | Defaults 0.16 / 0.02 / 0.0 |
| Config | `<side>_thermal_flow_settle_duration` | float, s | Default 0 (see [Pump](#pump)), 0–30 |
| Config | `<side>_pump_cooldown_min_temperature` | float, °C | Default 32, 10–80 |
| State | `mode_state.mode` | enum | `Standby` or `Auto` |
| State | `<side>_should_flow` | bool | Pump requested |
| State | `<side>_heating` | bool | Heating relay closed |
| State | `<side>_cooling_mode` | nullable enum | `Low`, `Ramp`, `Max` or `null` |
| State | `<side>_heating_startup_wait_active` | bool | Waiting for proven flow before heating |
| State | `<side>_pump_cooldown_active` | bool | Pump after-run running |
| State | `<side>_thermal_safety_state.thermal_delay` | float, s | Settle duration in effect |
| State | `<side>_thermal_safety_state.cooldown_min_temperature` | float, °C | Pump cooldown min temperature in effect |
| Measurement | `<side>_flow` | float, l/min | |
| Measurement | `<side>_temperature` | float, °C | |
| Measurement | `<side>_revolutions` | float, % | Current fan value |
| Measurement | `<side>_power` | float, W | 700 or 0 |
| Measurement | `<side>_total_energy` | float, Wh | Since backend start |
| Measurement | `<side>_pump_cooldown_remaining` | float, s | 0 when idle |
| Measurement | `<side>_heating_startup_wait_remaining` | float, s | Full settle duration when idle |
| Command | `state.set_standby`, `state.set_auto` | – | Switch the mode |
| Command | `pump.start_<side>_pump`, `pump.stop_<side>_pump` | – | Request or withdraw flow |
| Event | `notice_event` | `title`, `message` | Control resets and low-flow pump stops |

The notice titles are `<Left/Right> Reservoir: Thermal Control Reset` (with the reason: target temperature, heating tolerance, cooling tolerance, PID settings or pump command changed) and `<Left/Right> Reservoir: Pump Turned Off`.

### Legacy adapter

The UI sends mutations to `POST /api/v1/machine/mutate` (see [API](API#rest-api)). The adapter maps them like this:

| Mutation | Becomes |
|---|---|
| `SetAquaPathMode` (`"Standby"` / `"Auto"`) | Command `state.set_standby` / `state.set_auto` |
| `SetLeftTemperature`, `SetRightTemperature` | Config `<side>_target_temperature` |
| `SetLeftFlow`, `SetRightFlow` (`true` / `false`) | Command `pump.start_<side>_pump` / `pump.stop_<side>_pump` |
| `SetLeftRevolutions`, `SetRightRevolutions` | Config `<side>_fan_max_revolutions` |
| `SetLeftHeatingTolerance`, `SetRightHeatingTolerance` | Config `<side>_tolerance_config.heating` |
| `SetLeftCoolingTolerance`, `SetRightCoolingTolerance` | Config `<side>_tolerance_config.cooling` |
| `SetLeftPidKp` … `SetRightPidKd` | Config `<side>_pid_config.kp` / `.ki` / `.kd` |
| `SetLeftThermalFlowSettleDuration`, `SetRightThermalFlowSettleDuration` | Config `<side>_thermal_flow_settle_duration` |
| `SetLeftPumpCooldownMinTemperature`, `SetRightPumpCooldownMinTemperature` | Config `<side>_pump_cooldown_min_temperature` |
| `SetAmbientTemperatureCalibration` | Config `ambient_temperature_calibration` |

Example body:

```json
{
  "machine_identification_unique": {
    "machine_identification": { "vendor": 1, "machine": 9 },
    "serial": 1
  },
  "data": { "SetLeftTemperature": 30.0 }
}
```

On the machine's Socket.IO namespace `/machine/1/9/<serial>` (see [API](API#socketio)) the adapter emits:

- **`StateEvent`**: `is_default_state`, `mode_state.mode`, `ambient_temperature_calibration`, and per side (`left`, `right`) `flow_states` (`flow`, `should_flow`), `temperature_states` (`temperature`, `target_temperature`), `fan_states` (`revolutions`, `max_revolutions`), `cooling_mode_states` (`mode`), `tolerance_states` (`heating`, `cooling`), `pid_states` (`kp`, `ki`, `kd`) and `thermal_safety_states` (`thermal_delay`, `cooldown_min_temperature`). `target_temperature` and `max_revolutions` are the config values.
- **`LiveValuesEvent`**: the measurements above, plus `<side>_heating`, `<side>_heating_startup_wait_active`, `<side>_pump_cooldown_active` and `<side>_cooling_mode`.

Neither event is emitted until every property it contains is registered, so a partial payload never goes out.

## Limitations and troubleshooting

- **Heater doesn't come on.** Heating needs Auto, the pump switched on, at least 0.2 l/min of flow, and that flow held for the thermal safety delay (10 s by default). While the Control tab shows *Thermal Delay*, the loop is waiting for proven flow.
- **Pump switches itself off.** The flow stayed below 0.2 l/min for 5 s after the 15 s priming time. Check the water level, the pump and the flow probe. A flow of exactly 0 l/min can also mean an AS006 wiring fault.
- **Temperature reads 0 °C.** The EL3024 reports a wiring error or the reading can't be converted; errors read as 0. With working flow, a reading of 0 °C looks like a large heating demand, so check the temperature probe first.
- **Pump keeps running after Off or Standby.** That's the after-run: the heater was on within the settle duration, so the pump circulates for that long (shown as *Thermal Delay*).
- **Pump switch shows On but the pump doesn't run.** The pump is only allowed after the machine has been in Auto once since the backend started. After that, the pump can also be run in Standby (heating and cooling stay off).
- **Target can't be set lower.** The minimum target is the ambient calibration (at least 10 °C). Lower the ambient calibration on the Config tab if the room is really cooler.
- **Thermal safety settings are greyed out.** They can only be changed in Standby. Writes made in Auto (for example through the API) are stored but not applied.
- **No notices appear.** The frontend shows `NoticeEvent` messages as toasts, but the legacy Socket.IO namespace doesn't forward machine events, so the *Thermal Control Reset* and *Pump Turned Off* notices don't reach the UI. A low-flow trip is still visible because the pump switch falls back to Off.
- **Settings are back to default after a restart.** Config values are held in memory; the backend doesn't save them.
- **Cooling doesn't start.** Cooling needs Auto and flow present (pump on, at least 0.2 l/min). It also waits for the 5 s relay dwell after the last switch.

## Source map

| Component | Code |
|---|---|
| Machine, mode, notices | [`aquapath/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/mod.rs) |
| Hardware build, port map, commands | [`aquapath/new.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/new.rs) |
| Act loop | [`aquapath/act.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/act.rs) |
| Config and command handlers | [`aquapath/api.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/api.rs) |
| Reservoir: config, state, measurements per side | [`aquapath/reservoir.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/reservoir.rs) |
| Controller | [`aquapath/controller/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/aquapath/controller) |
| PID | [`qitech_control_core/src/controllers/pid.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/pid.rs) |
| AS006 conversion | [`ethercat_hal/src/io/as006.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/io/as006.rs) |
| Schema | [`schemas/aquapath_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/aquapath_v1.yaml) |
| Legacy adapter | [`api/legacy/adapter/aquapath_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/aquapath_v1.rs) |
| Frontend | [`electron/src/machines/aquapath/aquapath1/`](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/aquapath/aquapath1) |
