The Winder V2 winds filament onto a spool: a puller draws the filament at a set speed, a tension arm measures the slack between puller and spool, the spool speed follows the tension arm, and a traverse lays the filament across the spool.

| | Winder V2 | Winder V2 (EL7031-0030 spool) |
|---|---|---|
| `properties.ts` `name` / `version` | `Winder` / `V2` | `Winder` / `V2_SPOOL_7031` |
| Software type | `WinderV1_Regular` | `WinderV1_7031_Spool` |
| Schema | [`qitech_control/schemas/winder_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/winder_v1.yaml) | [`qitech_control/schemas/winder_v1_7031_0030_spool.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/winder_v1_7031_0030_spool.yaml) |
| Vendor / machine ID | 1 (QiTech) / 2 | 1 (QiTech) / 98 (`0x62`) |
| Frontend slug | `winder2` | `winder2_7031` |
| Route | `/_sidebar/machines/winder2/$serial/` + `control`, `manual`, `settings`, `graphs`, `presets` | `/_sidebar/machines/winder2_7031/$serial/` + the same five pages |
| Operating manual | [Winder-Manual](Winder-Manual) | [Winder-Manual](Winder-Manual) |

Both variants are one Rust type, `WinderV1<const VARIANT: usize>` in [`qitech_control/src/machines/winder_v2/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/winder_v2). They differ only in the spool stepper terminal and in the schema name and machine ID; the two schemas are otherwise identical. Both are registered in [`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) with `.machine::<WinderV1_Regular>()` and `.machine::<WinderV1_7031_Spool>()`.

**XL Winder:** the XL Winder (*XL Winder V1* in [QiTech-Machines](QiTech-Machines)) runs the same software as the Winder V2: machine ID 2, `WinderV1_Regular`, slug `winder2`. The only XL-specific part is the **Traverse Size** switch on the Settings page (Standard 180 mm / XL 385 mm). It only changes the upper bound the UI offers for the outer traverse limit and is stored in the browser (`localStorage` key `winder2_xl_mode`). The backend always accepts an outer limit of up to 385 mm.

## Hardware

`build.rs` looks up each terminal by its device role (`find_ethercat_device_and_addr`). The role labels come from `device_roles` in [`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts).

| Role | Role label | Winder V2 | Winder V2 (EL7031-0030 spool) | Purpose |
|---|---|---|---|---|
| 0 | Bus Coupler | EK1100 | EK1100 | EtherCAT coupler |
| 1 | 2x Digital Output | EL2002 | EL2002 | Output 1: laser pointer |
| 2 | 1x Stepper Spool | EL7041-0052 | EL7031-0030 | Spool motor |
| 3 | 1x Stepper Traverse | EL7031 | EL7031 | Traverse motor. Its first digital input is the traverse end stop, its step counter the traverse position |
| 4 | 1x Stepper Puller | EL7031-0030 | EL7031-0030 | Puller motor. Its analog input reads the tension arm angle sensor |

At start-up, [`build.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/build.rs) writes this CoE configuration to each stepper terminal and enables DC SYNC0 on it. All steppers run in *direct velocity* mode.

| Terminal (role) | Max. current | Speed range | PDO assignment |
|---|---|---|---|
| EL7041-0052 (spool, Winder V2) | 2.8 A | 2000 full steps/s (driver default) | velocity control compact (driver default) |
| EL7031-0030 (spool, EL7031-0030 variant) | 2.7 A | 2000 full steps/s | velocity control compact |
| EL7031 (traverse) | 1.5 A | 1000 full steps/s | velocity control compact |
| EL7031-0030 (puller and tension arm) | 2.7 A | 1000 full steps/s | velocity control compact |

The mechanical constants are hard-coded:

| Axis | Constant |
|---|---|
| Puller | 200 steps/rev, 8 cm wheel diameter |
| Spool | 200 steps/rev |
| Traverse | 200 steps/rev, 32 mm travel per rev; the position is read in 64 microsteps (12 800 counts per 32 mm) |
| Tension arm | analog input in volts, 0–5 V = one revolution |

`properties.ts` lists the accepted revisions: EK1100 `0x120000`, EL2002 `0x110000` and `0x120000`, EL7031 `0x190000` and `0x1a0000`, EL7031-0030 `0x10001e`, EL7041-0052 `0x100034`.

Wiring and electrical diagrams are in the [Winder-Manual](Winder-Manual). To assign the terminals to their roles, see [Hardware-Setup](Hardware-Setup) and [Identification](Identification#ethercat-terminals).

## How it works

```mermaid
flowchart LR
  AI["Tension arm sensor<br/>EL7031-0030 analog input"]:::hardware
  TA["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/tension_arm.rs'>Tension arm</a><br/>angle"]:::control
  SSC["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/spool/speed_controller.rs'>Spool speed controller</a><br/>min/max or adaptive"]:::control
  ASC["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/converters/angular_step_converter.rs'>AngularStepConverter</a><br/>200 steps/rev"]:::control
  SM["Spool stepper<br/>EL7041-0052 or EL7031-0030"]:::hardware
  LA["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/laser_v1.rs'>Laser V1</a><br/>diameter, diameter.target"]:::control
  RP["<a href='https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/machine/subscribe.rs'>RemoteProperty</a><br/>laser subscription"]:::framework
  PSC["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/puller/speed_controller.rs'>Puller speed controller</a><br/>direct or adaptive"]:::control
  JL["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/second_degree_motion/linear_jerk_speed_controller_dt.rs'>LinearJerkSpeedControllerDT</a><br/>speed, acceleration, jerk limits"]:::control
  LSP["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/converters/linear_step_converter.rs'>LinearStepConverter</a><br/>8 cm wheel"]:::control
  PM["Puller stepper<br/>EL7031-0030"]:::hardware
  TR["<a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/traverse/mod.rs'>Traverse</a><br/>homing and traversing"]:::control
  LST["LinearStepConverter<br/>32 mm per rev"]:::control
  TM["Traverse stepper and end stop<br/>EL7031"]:::hardware

  AI --> TA -->|"arm angle"| SSC
  LA --> RP -->|"diameter"| PSC
  PSC -->|"target speed"| JL
  SSC -.->|"reads puller speed"| JL
  JL --> LSP --> PM
  SSC --> ASC --> SM
  SSC -->|"spool rpm"| TR
  TR --> LST --> TM
  TM -->|"position, end stop"| TR

  classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
  classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
  classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
  classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| Tension arm | [`winder_v2/tension_arm.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/tension_arm.rs) |
| Spool speed controller | [`winder_v2/spool/speed_controller.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/spool/speed_controller.rs) |
| AngularStepConverter | [`qitech_control_core/src/converters/angular_step_converter.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/converters/angular_step_converter.rs) |
| Laser V1 | [`qitech_control/src/machines/laser_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/laser_v1.rs) |
| RemoteProperty, subscriptions | [`qitech_framework/src/machine/subscribe.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/machine/subscribe.rs) |
| Puller speed controller | [`winder_v2/puller/speed_controller.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/puller/speed_controller.rs) |
| LinearJerkSpeedControllerDT | [`qitech_control_core/src/controllers/second_degree_motion/linear_jerk_speed_controller_dt.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/second_degree_motion/linear_jerk_speed_controller_dt.rs) |
| LinearStepConverter | [`qitech_control_core/src/converters/linear_step_converter.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/converters/linear_step_converter.rs) |
| Traverse | [`winder_v2/traverse/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/traverse/mod.rs) |

### Act loop

`act` in [`winder_v2/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/mod.rs) runs every cycle in this order:

1. **Tension arm** `update()`: reads the analog input and updates `tension_arm.angle`. If the input can't be read, `act` returns an `ActError` with impact `Degraded` (the machine stays registered) and skips the rest of the cycle.
2. **Spool** `update(dt, puller, tension_arm)`: computes the filament tension and the spool target speed, adds `puller.speed × dt` to `spool.progress` and writes the speed to the spool stepper. The puller updates after the spool, so the spool works with the puller speed of the previous cycle.
3. **Puller** `update(dt, laser_subscription)`: updates the adaptive modulation from the laser (if subscribed), computes the target speed, applies the speed, acceleration and jerk limits and writes the speed to the puller stepper. A failed write returns a `Degraded` error.
4. **Traverse** `update(dt, spool rpm)`: reads the end stop and the position, advances the state machine and sets the traverse speed.
5. **Automatic spool action**: switches the winder to Hold or Pull once `spool.progress` reaches the target length, see [Automatic spool action](#automatic-spool-action).

## Controllers

### Tension arm

[`tension_arm.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/tension_arm.rs) turns the voltage of the arm's angle sensor into an angle. The operating manual calls the arm the *load arm*.

- **Input:** the analog input of the puller terminal EL7031-0030, in volts. 0–5 V maps to 0–1 revolution (modulo one revolution).
- **Zero:** `tension_arm.set_zero` (UI: *Set Zero Point*) stores the current raw angle as the zero point, `tension_arm.zero` (revolutions, `null` until the arm is zeroed).
- **Output:** `tension_arm.angle` = raw angle − zero, wrapped into 0°–360°. Values from 270° up are reported as negative, so the range is −90° to 270°.

Winding requires a zeroed arm. The zero point lives in memory only and is lost when the server restarts. The tension arm has no config parameters.

### Spool speed controller

[`spool/speed_controller.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/spool/speed_controller.rs) sets the spool speed from the tension arm.

**Filament tension.** [`utils/filament_tension.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/utils/filament_tension.rs) converts the arm angle into a normalised tension, `spool.speed_controller.filament_tension`. It computes the filament path length puller → arm tip → traverse from fixed geometry and scales it so that 20° = 0.0 (slack, spool speeds up) and 90° = 1.0 (tight, spool slows down). Outside 20°–90° the tension is `null` and both algorithms target 0 rpm.

**Algorithms** (`spool.speed_controller.algorithm`):

- **Min/max** ([`speed_algorithm_min_max.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/spool/speed_algorithm_min_max.rs)): target = `speed_min + f(1 − tension) × (speed_max − speed_min)` with the exponential curve `f(x) = (e^(2x) − 1) / (e^2 − 1)`, which makes the speed more sensitive at low tension. An [`AngularAccelerationSpeedController`](https://github.com/qitechgmbh/control/blob/master/qitech_control_core/src/controllers/first_degree_motion/angular_acceleration_speed_controller.rs) limits the acceleration to 0.5/s × the higher of the target speed and the highest output speed of the last 5 s.
- **Adaptive** ([`speed_algorithm_adaptive.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/spool/speed_algorithm_adaptive.rs)): learns an effective spool radius, `spool.speed_controller.adaptive.speed_factor` (starts at 4.25 cm, limited to 4.25–20 cm). Whenever the tension is valid, also outside Wind mode, the factor changes by `(tension − tension_target) × radius_learning_rate × Δt` (cm, Δt in s): too much tension makes it larger and the spool slower. The adaptive maximum speed is `puller.speed / speed_factor × max_speed_multiplier`, and the target is `speed_min + (1 − tension) × (adaptive maximum − speed_min)`. The acceleration limit is `adaptive maximum × acceleration_factor`; below a target of 0.1 rad/s it is multiplied by `deacceleration_urgency_multiplier / (|target| + 0.01)`. It is never lower than 0.5 rad/s².

**Output.** The controller is enabled only in Wind mode; otherwise both algorithms ramp towards 0. The result is always clamped to `speed_min`…`speed_max`, stored as `spool.speed_controller.speed`, multiplied by the direction sign, converted to steps (200 steps/rev) and written to the spool stepper. `spool.rpm` is its absolute value.

**Progress.** Every cycle `spool.progress` changes by `puller.speed × Δt`, so it counts down while the puller runs in reverse. `spool.reset_progress` sets it to 0.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `spool.direction` | `forward` / `reverse` | `forward` | Sign of the spool speed |
| `spool.speed_controller.algorithm` | `adaptive` / `min_max` | `adaptive` | Speed algorithm |
| `spool.speed_controller.speed_min` | rpm | 0 | Lower clamp for both algorithms. Min/max: speed at tension 1.0 |
| `spool.speed_controller.speed_max` | rpm | 150 (max. 600) | Upper clamp for both algorithms. Min/max: speed at tension 0.0 |
| `spool.speed_controller.adaptive.tension_target` | 0–1 | 0.7 | Tension the adaptive algorithm steers to |
| `spool.speed_controller.adaptive.radius_learning_rate` | – | 0.5 | Gain of the speed-factor learning |
| `spool.speed_controller.adaptive.max_speed_multiplier` | – | 4.0 | Multiplier for the adaptive maximum speed |
| `spool.speed_controller.adaptive.acceleration_factor` | 1/s | 0.2 | Base acceleration as a fraction of the adaptive maximum speed |
| `spool.speed_controller.adaptive.deacceleration_urgency_multiplier` | – | 15 | Raises the acceleration limit when the target is close to 0 |

State: `spool.mode` (`standby` / `hold` / `wind`), `spool.speed_controller.enabled`. Measurements: `spool.rpm`, `spool.progress` (m), `spool.speed_controller.speed` (rpm), `spool.speed_controller.filament_tension` (0–1 or `null`), `spool.speed_controller.adaptive.speed_factor` (m). Command: `spool.reset_progress`.

### Puller

[`puller/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/puller/mod.rs) and [`puller/speed_controller.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/puller/speed_controller.rs) drive the puller wheel.

**Speed controller** (`puller.speed_controller.algorithm`, UI: *Speed Regulation* with the options *Fixed* and *Adaptive*):

- **Direct:** target = `speed_desired`.
- **Adaptive:** target = `speed_desired × (1 + modulation × speed_delta_max)`, never below 0. The laser diameter drives `modulation` (−1…1), see below.

**Output chain.** The target is used only while the puller is in Pull mode (winder Pull or Wind); otherwise it is 0. It is multiplied by the gear ratio (1, 5 or 10) and the direction sign, then a `LinearJerkSpeedControllerDT` limits it to ±50 m/min, ±5 m/min/s and ±10 m/min/s². The limited value is `puller.speed`. It is converted to steps (8 cm wheel, 200 steps/rev) and written to the puller stepper. The motor is enabled in Hold and Pull and disabled in Standby. The UI caps the target speed at 50 m/min divided by the gear ratio.

**Laser-adaptive mode.** When the winder is subscribed to a [Laser V1](Laser-DRE), `subscribe()` in `mod.rs` binds two `RemoteProperty` values of the laser: the measurement `diameter` and the config `diameter.target`. While the subscription exists, the modulation is updated every cycle, whichever algorithm is selected:

1. If `|diameter − target| ≤ tolerance_limit`: reset the distance counter and change nothing.
2. Otherwise add the pulled distance (`|puller.speed| × Δt`) to `puller.speed_controller.adaptive.distance_since_adjustment`.
3. Once the counter reaches `adjustment_distance`: change the modulation by `increase_per_step` (diameter too large: faster; too small: slower), clamp it to −1…1 and reset the counter.

Writing `puller.speed_controller.algorithm` through the API resets the modulation and the counter to 0. In the UI, turn on Settings → Puller → **Adaptive Speed (Experimental)** and pick the laser as **Reference Machine**. Only then does *Adaptive* appear under *Speed Regulation*.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `puller.direction` | `forward` / `reverse` | `forward` | Sign of the puller speed |
| `puller.gear_ratio` | `one_to_one` / `one_to_five` / `one_to_ten` | `one_to_one` | Multiplies the target speed by 1, 5 or 10 before the limits |
| `puller.speed_controller.algorithm` | `direct` / `adaptive` | `direct` | Speed algorithm |
| `puller.speed_controller.speed_desired` | m/min | 0 | Target speed; base speed in adaptive mode |
| `puller.speed_controller.adaptive.speed_delta_max` | fraction | 0 | Relative speed change at modulation ±1 (UI: *Max Speed Deviation*, %) |
| `puller.speed_controller.adaptive.increase_per_step` | fraction | 0 | Modulation change per step (UI: *Change Per Step*, %) |
| `puller.speed_controller.adaptive.tolerance_limit` | mm | 0 | Dead band around the diameter target (UI: *Allowed Diameter Deviation*) |
| `puller.speed_controller.adaptive.adjustment_distance` | m | 0 | Pulled length between two steps (UI: *Distance Between Steps*) |

The speed, acceleration and jerk limits and the wheel size are constants in `puller/mod.rs`, not config. State: `puller.mode` (`standby` / `hold` / `pull`). Measurements: `puller.speed` (m/min, after gear ratio, direction and limits), `puller.speed_controller.speed_target` (m/min, before them), `puller.speed_controller.adaptive.modulation`, `puller.speed_controller.adaptive.distance_since_adjustment` (m).

### Traverse

[`traverse/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/traverse/mod.rs) moves the filament guide between the inner and the outer limit. Position 0 is the end stop; positive is outward.

- **Inputs:** the end stop (first digital input of the EL7031), the EL7031 step counter (`traverse.position`, mm) and the spool rpm.
- **Homing** (UI: *Go to Home*): moves to the end stop fast, backs off, approaches it again slowly, sets the counter to 0 and checks after 100 ms that the position is still 0 (±0.01 mm). Then `traverse.homed` is true. See [States and modes](#states-and-modes).
- **Traversing** (Wind mode): first moves out at 100 mm/s, then runs back and forth between `limit_inner + padding` and `limit_outer − padding` at `spool rev/s × step_size`, so every spool revolution moves the guide by one step size.
- **Manual moves** (`goto_limit_inner`, `goto_limit_outer`): 100 mm/s, 10 mm/s for the last 1 mm, stop within 0.01 mm.
- **Mode side effects:** entering Hold (winder Hold or Pull, coming from Standby or Wind) starts homing, entering Traverse (winder Wind) starts traversing, and Standby switches the motor off.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `traverse.limit_inner` | mm | 22 | Inner turning point. Range 0 … `limit_outer` − 0.9 |
| `traverse.limit_outer` | mm | 92 | Outer turning point. Range `limit_inner` + 0.9 … 385 |
| `traverse.step_size` | mm | 1.75 | Traverse travel per spool revolution (winding pitch) |
| `traverse.padding` | mm | 0.88 | Distance from each limit at which the traverse turns |

When one limit is written through the API, the bound of the other limit moves with it (minimum gap 0.9 mm) and its value is clamped if needed.

| Command | Allowed when |
|---|---|
| `traverse.goto_home` | Traverse in Hold mode (winder Hold or Pull), not homing, not traversing |
| `traverse.goto_limit_inner` | Hold mode, homed, not homing, not traversing, not already moving in |
| `traverse.goto_limit_outer` | Hold mode, homed, not homing, not traversing, not already moving out |

State: `traverse.mode` (`standby` / `hold` / `traverse`), `traverse.state`, `traverse.homed`, `traverse.endstop_triggered`. Measurement: `traverse.position` (mm).

### Laser pointer

[`laser_pointer.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/laser_pointer.rs) switches output 1 of the EL2002 with `laser_pointer.enable` / `laser_pointer.disable` and reports `laser_pointer.enabled`. It is independent of the mode.

### Automatic spool action

`check_spool_automatic_action` in [`mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/mod.rs) stops or pulls after a set length. Every cycle, if the action isn't `no_action` and `spool.progress` ≥ `required_meters`, it sets the winder mode to Hold or Pull, the same way the mode commands do. In the UI this is the **Spool Autostop** card on the control page.

| Parameter | Unit | Default | Description |
|---|---|---|---|
| `spool_automatic.required_meters` | m | 250 | Length after which the action runs (UI: *Target Length*) |
| `spool_automatic.action` | `no_action` / `pull` / `hold` | `no_action` | Mode to switch to |

## States and modes

The winder mode (`mode`) sets the mode of each component:

| Winder mode | Spool | Puller | Traverse |
|---|---|---|---|
| Standby | `standby`: motor off | `standby`: motor off | `standby`: motor off |
| Hold | `hold`: motor on, controller off | `hold`: motor on, speed 0 | `hold`: homes on entry |
| Pull | `hold`: motor on, controller off | `pull`: runs at the target speed | `hold`: homes on entry |
| Wind | `wind`: motor on, controller on | `pull`: runs at the target speed | `traverse`: traverses |

```mermaid
stateDiagram-v2
  [*] --> Standby
  Standby --> Hold: mode.hold
  Hold --> Pull: mode.pull
  Pull --> Hold: mode.hold or auto action
  Hold --> Wind: mode.wind
  Pull --> Wind: mode.wind
  Wind --> Pull: mode.pull or auto action
  Wind --> Hold: mode.hold or auto action
```

The diagram shows the usual path. `mode.standby`, `mode.hold` and `mode.pull` are accepted in every mode, so Standby is reachable from everywhere and Pull and Wind can be entered straight from Standby. `mode.wind` is refused unless the tension arm is zeroed, the traverse is homed and the traverse isn't homing.

The traverse state machine (`traverse.state`); the state names are the reported values:

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> going_in: goto_limit_inner
  idle --> going_out: goto_limit_outer
  going_in --> idle: at limit_inner
  going_out --> idle: at limit_outer
  idle --> Homing: goto_home or mode Hold
  Traversing --> Homing: mode Hold
  Homing --> idle: position 0 confirmed
  idle --> Traversing: mode Traverse
  state Homing {
    [*] --> initialize
    initialize --> escape_endstop: end stop pressed
    initialize --> find_endstop_coarse: end stop free
    escape_endstop --> find_endstop_fine_distancing: released
    find_endstop_coarse --> find_endstop_fine_distancing: pressed
    find_endstop_fine_distancing --> find_endstop_fine: released
    find_endstop_fine --> validate: pressed
    validate --> initialize: position not 0
  }
  state Traversing {
    state "going_out, traverse" as first_out
    [*] --> first_out
    first_out --> traversing_in: at outer turn
    traversing_in --> traversing_out: at inner turn
    traversing_out --> traversing_in: at outer turn
  }
```

| Homing state | Traverse speed |
|---|---|
| `initialize` | 0; checks the end stop |
| `escape_endstop` | +10 mm/s until the end stop is released |
| `find_endstop_coarse` | −100 mm/s until the end stop is pressed |
| `find_endstop_fine_distancing` | +2 mm/s until the end stop is released |
| `find_endstop_fine` | −2 mm/s until the end stop is pressed; then the counter is set to 0 |
| `validate` | 0 for 100 ms; homed if the position is 0 ± 0.01 mm, otherwise back to `initialize` |

A mode change can start homing or traversing from any state, not only from `idle`. The first outward run of traversing is reported as `going_out (traverse)`.

## API

The schema lists the config, state, measurements and commands below. The winder has no events. The laser subscription is defined in code (`subscribe()` in `mod.rs`).

| Kind | Paths |
|---|---|
| Config | `spool.direction`, `spool.speed_controller.*`, `puller.direction`, `puller.gear_ratio`, `puller.speed_controller.*`, `traverse.limit_inner`, `traverse.limit_outer`, `traverse.step_size`, `traverse.padding`, `spool_automatic.required_meters`, `spool_automatic.action` |
| State | `mode`, `spool.mode`, `spool.speed_controller.enabled`, `puller.mode`, `traverse.mode`, `traverse.state`, `traverse.homed`, `traverse.endstop_triggered`, `tension_arm.zero`, `laser_pointer.enabled` |
| Measurements | `spool.rpm`, `spool.progress`, `spool.speed_controller.speed`, `spool.speed_controller.filament_tension`, `spool.speed_controller.adaptive.speed_factor`, `puller.speed`, `puller.speed_controller.speed_target`, `puller.speed_controller.adaptive.modulation`, `puller.speed_controller.adaptive.distance_since_adjustment`, `traverse.position`, `tension_arm.angle` |
| Commands | `mode.standby`, `mode.hold`, `mode.pull`, `mode.wind`, `spool.reset_progress`, `traverse.goto_home`, `traverse.goto_limit_inner`, `traverse.goto_limit_outer`, `tension_arm.set_zero`, `laser_pointer.enable`, `laser_pointer.disable` |
| Subscription | Laser V1 as provider: measurement `diameter`, config `diameter.target` |

Enum values are written in snake_case, as in the schema. Most enums are reported as the Rust variant name (for example `Standby`, `OneToOne`); `traverse.state` is reported in snake_case.

The frontend reaches the winder through the legacy adapter in [`qitech_control/src/api/legacy/adapter/winder_v1/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api/legacy/adapter/winder_v1), which serves both variants. The generic mechanism is described in [API](API#rest-api) and [API](API#socketio).

**Mutations** (`POST /api/v1/machine/mutate`, [`request.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/winder_v1/request.rs)):

| Mutation | Backend request |
|---|---|
| `SetMode` (`Standby` / `Hold` / `Pull` / `Wind`) | command `mode.<mode>` |
| `SetTraverseLimitInner`, `SetTraverseLimitOuter`, `SetTraverseStepSize`, `SetTraversePadding` | config `traverse.*` |
| `GotoTraverseHome`, `GotoTraverseLimitInner`, `GotoTraverseLimitOuter` | command `traverse.goto_*` |
| `EnableTraverseLaserpointer` (bool) | command `laser_pointer.enable` / `laser_pointer.disable` |
| `SetPullerRegulationMode` (`Speed` / `Diameter`) | config `puller.speed_controller.algorithm` (`direct` / `adaptive`) |
| `SetPullerTargetSpeed` | config `puller.speed_controller.speed_desired` |
| `SetPullerForward` (bool), `SetPullerGearRatio` | config `puller.direction`, `puller.gear_ratio` |
| `SetPullerAdaptiveMaxSpeedChangePercent`, `SetPullerAdaptiveStepPercent`, `SetPullerAdaptiveAcceptedDifference`, `SetPullerAdaptiveAdjustmentIntervalMeters` | config `puller.speed_controller.adaptive.*` |
| `SetPullerAdaptiveReferenceMachine` | subscribe the winder to that laser; `null` is not implemented |
| `SetSpoolRegulationMode` (`Adaptive` / `MinMax`), `SetSpoolMinMaxMinSpeed`, `SetSpoolMinMaxMaxSpeed`, `SetSpoolForward` | config `spool.speed_controller.*`, `spool.direction` |
| `SetSpoolAdaptive*` (5 parameters) | config `spool.speed_controller.adaptive.*` |
| `SetSpoolAutomaticRequiredMeters`, `SetSpoolAutomaticAction` | config `spool_automatic.*` |
| `ResetSpoolProgress` | command `spool.reset_progress` |
| `ZeroTensionArmAngle` | command `tension_arm.set_zero` |

**Socket.IO events** on the machine namespace `/machine/1/2/<serial>` or `/machine/1/98/<serial>`:

- `StateEvent` ([`state.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/winder_v1/state.rs)): `traverse_state`, `puller_state`, `spool_speed_controller_state`, `spool_automatic_action_state`, `mode_state` (`mode`, `can_wind`) and `tension_arm_state` (`zeroed`), plus `is_default_state` and `puller_reference_machine`. `can_wind` mirrors the check of `mode.wind`.
- `LiveValuesEvent` ([`measurements.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/winder_v1/measurements.rs)): `traverse_position`, `puller_speed`, `spool_rpm`, `spool_progress`, `tension_arm_angle`.

The frontend schemas of both events are in `winder2Namespace.ts` in each frontend folder.

## Limitations and troubleshooting

| Symptom | Cause in the code |
|---|---|
| *Wind* is refused | `mode.wind` needs a zeroed tension arm and a homed traverse that isn't homing. The reason is `tension arm is not zeroed`, `traverse is not homed` or `traverse is homing`. |
| *Go to Home* or a limit move is refused | The traverse commands need Hold mode (winder Hold or Pull), see the [command table](#traverse). |
| Zero point, homing and settings are gone after a restart | The backend keeps them in memory only; every config value starts at its default. The winder's [Presets](Presets) page re-applies the traverse, puller and spool min/max settings, but not the spool adaptive parameters. |
| Spool stops or runs at `speed_min` while winding | The arm is outside 20°–90° (`filament_tension` is `null`). Check the arm and its sensor, and set the zero point again. |
| Spool doesn't go above 150 rpm with the adaptive algorithm | `speed_max` (default 150 rpm) clamps both algorithms, but the Settings page shows *Maximum Speed* only for Min/Max. |
| Winder keeps falling back to Hold or Pull | The automatic spool action fires every cycle while `spool.progress` ≥ the target length. Reset the progress or set the action to *No action*. |
| Adaptive puller has no effect | The four `puller.speed_controller.adaptive.*` parameters default to 0. *Max Speed Deviation* can only be edited while the regulation is *Fixed*. |
| Clearing the reference machine doesn't release the laser | Unsubscribing isn't implemented; the backend logs `Unsubscribe not yet implemented`. Switch the regulation to *Fixed* to stop the adaptation. |
| XL traverse limit isn't offered | The *Traverse Size* switch is stored per browser. Set it to XL on the panel you use. |
| Rewinder V1 can't be operated | The Rewinder (slug `rewinder`, machine ID 3) has a UI in `electron/src/machines/winder/rewinder/` but no backend in 4.0. |

## Source map

| Part | Code |
|---|---|
| Machine type, act loop, subscription, mode logic | [`qitech_control/src/machines/winder_v2/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/mod.rs) |
| Hardware set-up, mode commands, variants | [`qitech_control/src/machines/winder_v2/build.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/build.rs) |
| Modes, laser subscription type | [`qitech_control/src/machines/winder_v2/types.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/types.rs) |
| Puller | [`qitech_control/src/machines/winder_v2/puller/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/winder_v2/puller) |
| Spool | [`qitech_control/src/machines/winder_v2/spool/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/winder_v2/spool) |
| Traverse | [`qitech_control/src/machines/winder_v2/traverse/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/winder_v2/traverse) |
| Tension arm | [`qitech_control/src/machines/winder_v2/tension_arm.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/tension_arm.rs) |
| Laser pointer | [`qitech_control/src/machines/winder_v2/laser_pointer.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/laser_pointer.rs) |
| Filament tension geometry | [`qitech_control/src/machines/winder_v2/utils/filament_tension.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/utils/filament_tension.rs) |
| Schemas | [`qitech_control/schemas/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/schemas) |
| Registration | [`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) |
| Legacy API adapter | [`qitech_control/src/api/legacy/adapter/winder_v1/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api/legacy/adapter/winder_v1) |
| Motion controllers and converters | [`qitech_control_core/src/controllers/`](https://github.com/qitechgmbh/control/tree/master/qitech_control_core/src/controllers), [`qitech_control_core/src/converters/`](https://github.com/qitechgmbh/control/tree/master/qitech_control_core/src/converters) |
| Frontend, Winder V2 | [`electron/src/machines/winder/winder2/`](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/winder/winder2) |
| Frontend, EL7031-0030 spool variant | [`electron/src/machines/winder/winder2_7031/`](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/winder/winder2_7031) |
| Machine properties, device roles | [`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts) |
| Routes | [`electron/src/routes/routes.tsx`](https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx) |
