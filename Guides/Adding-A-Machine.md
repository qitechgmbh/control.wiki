A new machine is a schema, a Rust type that the framework builds and runs, a legacy adapter that feeds the UI, and a frontend module with its own pages.

## Anatomy of a machine

| Piece | File | Job |
|---|---|---|
| Schema | `qitech_control/schemas/<snake_case_type>.yaml` | Identification plus every config property, state property, measurement, event and command, each with a type. |
| Struct | `qitech_control/src/machines/…` | Hardware handles and typed property handles. `#[derive(Machine)]` links it to its schema. |
| Build | `impl MachineBuild` | Runs once at startup: finds the devices, configures them, registers the properties. |
| Act | `impl Machine` | `act(dt)` runs every runtime tick and returns an `ActResult`. |
| Registration | `machines/mod.rs`, `main.rs` | Makes the type known to the runtime. |
| Legacy adapter | `qitech_control/src/api/legacy/adapter/<m>.rs` | Turns UI mutations into runtime requests and runtime data into Socket.IO events. |
| Frontend | `electron/src/machines/…`, `routes.tsx` | Machine entry, namespace, hook and pages. |

```mermaid
flowchart LR
    subgraph BE["backend: qitech_control"]
        direction TB
        S["1. <a href='https://github.com/qitechgmbh/control/tree/master/qitech_control/schemas'>schema YAML</a>"]:::control
        T["2. struct with<br/>derive Machine"]:::control
        B["3. <a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine/build'>impl MachineBuild</a>"]:::framework
        A["4. impl Machine<br/>act dt"]:::framework
        R["5. <a href='https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs'>register in main.rs</a>"]:::control
        L["6. <a href='https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api/legacy/adapter'>legacy adapter</a>"]:::control
        S --> T --> B --> A --> R --> L
    end
    subgraph FE["frontend: electron"]
        direction TB
        P["1. <a href='https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts'>properties.ts</a>"]:::frontend
        N["2. namespace, hook,<br/>pages"]:::frontend
        RT["3. <a href='https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx'>routes.tsx</a>"]:::frontend
        P --> N --> RT
    end
    H["assign hardware<br/>and test"]:::hardware

    BE --> FE --> H

    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| schema YAML | [qitech_control/schemas](https://github.com/qitechgmbh/control/tree/master/qitech_control/schemas) |
| impl MachineBuild | [qitech_framework/src/machine/build](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine/build) |
| register in main.rs | [qitech_control/src/main.rs](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) |
| legacy adapter | [qitech_control/src/api/legacy/adapter](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api/legacy/adapter) |
| properties.ts | [electron/src/machines/properties.ts](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts) |
| routes.tsx | [electron/src/routes/routes.tsx](https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx) |

The existing machines, from simple to complex:

| Machine | Code | Shows |
|---|---|---|
| Laser V1 (`LaserV1`) | [`laser_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/laser_v1.rs), [`laser_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/laser_v1.yaml) | The smallest real machine: one Modbus RTU device, config, state, measurements and an event, in one file. |
| Aquapath V1 (`AquapathV1`) | [`aquapath/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/aquapath) | EtherCAT terminals found by role, DC sync0 setup, commands, `#[machine_build]` on a helper function. |
| Extruder V2 / V3, Winder V2 | [`extruder1/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/extruder1), [`winder_v2/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines/winder_v2) | One generic struct for several machine variants, controllers, and a subscription to another machine. |

## Backend steps

### 1. Write the schema

Create `qitech_control/schemas/<snake_case_type>.yaml`. `#[derive(Machine)]` finds the file by the struct name in snake case: `LaserV1` → `laser_v1.yaml`. This is the laser's schema, [`laser_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/laser_v1.yaml):

```yaml
qms_version: 1.0
revision: 1

identification:
  name: laser_v1
  vendor_id: 1
  machine_id: 6

config:
  diameter:
    target: !millimeter
    tolerance:
      upper: !millimeter
      lower: !millimeter
  global_warning: !boolean

state:
  in_tolerance: !boolean

measurements:
  diameter: !millimeter
  diameter_x: !?millimeter
  diameter_y: !?millimeter
  roundness: !?float

events:
  out_of_tolerance: !event
```

- **Paths**: nested keys become dotted paths, for example `diameter.tolerance.upper`.
- **Leaf types**: `!boolean`, `!integer`, `!float`, `!string`, `!enum [a, b]`, or a unit such as `!millimeter`. A `?` makes a leaf nullable: `!?millimeter` is an `Option<Length>` in Rust.
- **Events** are `!event` and can carry typed fields. **Commands** are `!command`, see [`aquapath_v1.yaml`](https://github.com/qitechgmbh/control/blob/master/qitech_control/schemas/aquapath_v1.yaml).
- **`vendor_id`** is 1 for QiTech. **`machine_id`** must be a number no machine has used before, see [Rules](#rules).

### 2. Declare the struct

```rust
#[derive(Machine)]
pub struct LaserV1 {
    device: Rc<RefCell<LaserDevice>>,
    diameter_target: ConfigProperty<Length>,
    in_tolerance: StateProperty<bool>,
    diameter: Measurement<Length>,
    diameter_x: Measurement<Option<Length>>,
    out_of_tolerance: EventEmitter<()>,
    // …
}
```

`#[derive(Machine)]` implements `MachineDescriptor`: it embeds the schema and takes `IDENTIFICATION` from it.

For one generic struct with several variants, implement `MachineDescriptor` by hand for each variant, as the winder does ([`winder_v2/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/mod.rs)). Keep `IDENTIFICATION` equal to the schema's `identification`:

```rust
impl MachineDescriptor for WinderV1<VARIANT_REGULAR> {
    const IDENTIFICATION: MachineIdentification = MachineIdentification {
        vendor_id: vendors::QITECH.id,
        machine_id: 2,
    };

    const SCHEMA: &'static str = include_str!("../../../schemas/winder_v1.yaml");
}
```

### 3. Build it

`MachineBuild::build` runs once at startup for every machine identity found on the hardware. It gets a `BuildContext` ([`machine/build`](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine/build)):

```rust
impl MachineBuild for LaserV1 {
    #[machine_build(LaserV1)]
    fn build(ctx: &mut BuildContext<'_>) -> Result<Self, BuildError> {
        let device = ctx.get_modbus_rtu_device::<LaserDevice>(0)?;

        let diameter_target = ctx
            .config::<millimeter>("diameter.target")
            .default(1.75)
            .minimum(0.0)
            .maximum(5.0)
            .build()?;
        // … the other config properties

        Ok(Self {
            device,
            diameter_target,
            in_tolerance: ctx.state::<bool>("in_tolerance").build()?,
            diameter: ctx.measurement::<millimeter>("diameter").build()?,
            out_of_tolerance: ctx.event("out_of_tolerance").build()?,
            // …
        })
    }
}
```

| `BuildContext` call | Use |
|---|---|
| `find_ethercat_device::<T>(role)` | The EtherCAT terminal with that role, as its driver type. |
| `find_ethercat_device_and_addr::<T>(role)` | The same, plus its bus address for configuration. |
| `get_ethercat_interface()` | The channel to the EtherCAT thread, for example for `enable_dc_sync0(addr)`. |
| `get_modbus_rtu_device::<T>(index)` | A Modbus RTU device bound to this machine. |
| `config::<T>(path)` | A config property. Builder: `.default()`, `.minimum()`, `.maximum()`, `.forbid_external_writes()`, `.on_external_changed()`. |
| `state::<T>(path)`, `measurement::<T>(path)` | A state property or measurement. Builder: `.initial()`. |
| `event(path)` | An `EventEmitter`. |
| `command(path)` | A command. Builder: `.execute(fn)`, `.can_execute(fn)`. |

`#[machine_build(T)]` checks at compile time that every `ctx.config("…")` path exists in `T`'s schema and that the type argument matches it. It works on any function that gets the `BuildContext`. The Aquapath finds its terminals by role in `build` and puts `#[machine_build(AquapathV1)]` on its `new` helper, which registers the properties ([`aquapath/new.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/aquapath/new.rs)).

EtherCAT terminals are configured here, while the bus is still in PRE-OP. CoE settings go through the driver's `write_config` (trait `ethercat_hal::coe::ConfigurableDevice`). The Winder V2 sets up one of its stepper terminals like this ([`winder_v2/new.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/new.rs)):

```rust
fn init_el7031_0030(
    ctx: &BuildContext,
    interface: EtherCATThreadChannel,
) -> BuildResult<Rc<RefCell<EL7031_0030>>> {
    let (dev, addr) = ctx.find_ethercat_device_and_addr::<EL7031_0030>(4)?;

    let config = EL7031_0030Configuration {
        // … operation mode, motor current, PDO assignment
        ..Default::default()
    };

    dev.borrow_mut()
        .write_config(interface.clone(), addr, &config)?;
    interface.enable_dc_sync0(addr)?;
    Ok(dev)
}
```

If `build` returns an error, only this machine is missing. The UI's machine list shows the error.

### 4. Write `act`

```rust
impl Machine for LaserV1 {
    fn act(&mut self, dt: Duration) -> ActResult {
        self.update_device(dt)?;

        if let Some(m) = self.device.borrow().measurement.clone() {
            self.diameter.set(convert(m.diameter));
        }

        let in_tolerance = self.compute_in_tolerance();
        if self.in_tolerance.set(in_tolerance) && !in_tolerance {
            self.out_of_tolerance.emit(&());
        }

        Ok(())
    }
}
```

`act` runs on every runtime tick, about every 100 µs, together with all other machines. `dt` is the time since the last tick. Read inputs, compute, then `set` state and measurements and `emit` events. `set` returns whether the value changed. What to return on failure: see [Rules](#rules).

### 5. Export and register

Export the type in [`qitech_control/src/machines/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/mod.rs):

```rust
pub mod laser_v1;
pub use laser_v1::LaserV1;
```

Add it to the runtime configuration in [`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs):

```rust
let mut config_rt = RuntimeConfiguration::new()
    // …
    .machine::<LaserV1>();
```

A machine driven by a Modbus RTU device also needs a branch in the assignment loop of `main.rs`, which binds its driver to the assigned port:

```rust
config_rt = if assignment.machine.machine == LaserV1::IDENTIFICATION {
    config_rt.modbus_rtu_device::<LaserDevice>(
        assignment.port,
        assignment.machine,
        assignment.slave_id,
        None,
    )
} else { /* warn */ config_rt };
```

### 6. Add the legacy adapter

The UI speaks the legacy API, so every machine needs an adapter in `qitech_control/src/api/legacy/adapter/<m>.rs` ([`laser_v1.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/laser_v1.rs)):

```rust
pub const ADAPTER: MachineLegacyDataAdapter = MachineLegacyDataAdapter {
    convert_request,          // UI mutation JSON -> Vec<RuntimeRequestKind>
    init_state_event,         // cached config + state -> StateEvent data
    init_measurements_event,  // cached measurements -> LiveValuesEvent data
};
```

`convert_request` maps each legacy mutation to runtime requests:

```rust
Mutation::SetTargetDiameter(v) => RuntimeRequestKind::SetConfigProperty {
    target: ident,
    path: "diameter.target".to_string(),
    value: ScalarValue::Float(v),
},
```

List the adapter in `adapter::get` in [`adapter/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/adapter/mod.rs):

```rust
LaserV1::IDENTIFICATION => Some(laser_v1::ADAPTER),
```

Without it the UI gets no events for the machine, and every mutation fails with `no such machine`. The event and mutation formats are in [API](API).

## Frontend steps

### 1. Add the machine entry

Add a `MachineProperties` entry to [`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts), and add it to the `machineProperties` list at the end of the file:

```ts
export const aquapath1: MachineProperties = {
  name: "Aquapath",
  version: "V1",
  slug: "aquapath1",
  icon: "lu:WavesHorizontal",
  machine_identification: { vendor: VENDOR_QITECH, machine: 0x0009 },
  device_roles: [
    {
      role: 0,
      role_label: "Bus Coupler",
      allowed_devices: [
        { vendor_id: 2, product_id: 0x44c2c52, revision: 0x120000 },
      ],
    },
    // … one entry per role
  ],
};
```

- `machine` must match the schema's `machine_id`.
- `device_roles` lists every EtherCAT role with the terminals (vendor, product, revision) allowed in it. The role numbers must match the ones `build` asks for. The EEPROM dialog on the setup page offers a terminal only the roles whose `allowed_devices` contain it.
- A Modbus RTU machine has `device_roles: []` and `modbus_rtu: true`, like `laser1`.

### 2. Add the machine module

Create `electron/src/machines/<family>/<slug>/`, for example [`laser/laser1/`](https://github.com/qitechgmbh/control/tree/master/electron/src/machines/laser/laser1):

| File | Content |
|---|---|
| `laser1Namespace.ts` | Zod schemas for the `StateEvent` and `LiveValuesEvent` data, the Zustand store, and the event handler for the machine's Socket.IO namespace. |
| `useLaser1.ts` | The hook the pages use: current state, live values, and one mutation per setter through `useMachineMutate`. |
| `Laser1Page.tsx` | The page shell with the machine's tabs. |
| `Laser1ControlPage.tsx`, … | The tab pages. |

A mutation is a Zod schema plus `useMachineMutate`:

```ts
const schemaTargetDiameter = z.object({ SetTargetDiameter: z.number() });
const { request: requestTargetDiameter } = useMachineMutate(schemaTargetDiameter);
```

The Zod schemas are written by hand. They must match what the adapter's `init_state_event`, `init_measurements_event` and `convert_request` produce, field by field.

### 3. Add the routes

In [`electron/src/routes/routes.tsx`](https://github.com/qitechgmbh/control/blob/master/electron/src/routes/routes.tsx), add a route `<slug>/$serial` under `machinesRoute`, child routes for the tabs, and add them to the route tree:

```tsx
export const laser1SerialRoute = createRoute({
  getParentRoute: () => machinesRoute,
  path: "laser1/$serial",
  component: () => <Laser1Page />,
});

export const laser1ControlRoute = createRoute({
  getParentRoute: () => laser1SerialRoute,
  path: "control",
  component: () => <Laser1ControlPage />,
});

// in the route tree:
laser1SerialRoute.addChildren([laser1ControlRoute /* , … */]),
```

More on the frontend: [Frontend](Frontend).

## Assign hardware and test

1. Start the backend and the UI: [Getting-Started](Getting-Started).
2. Assign the hardware: write machine, serial and role to each EtherCAT terminal's EEPROM ([Identification](Identification#ethercat-terminals)), or assign the Modbus device to its port ([Identification](Identification#modbus-devices)).
3. Restart the backend. Machines are built only at startup.
4. Open the machine from the machine list and check that live values arrive and every setter works.

## Rules

- **Never reuse a machine ID.** Terminals and Modbus assignments in the field store the ID. A reused ID makes the runtime build the wrong machine for them. Two registered schemas with the same ID stop the runtime at startup. Check both `qitech_control/schemas/` and `properties.ts`: the UI also lists machines that have no backend, such as Rewinder V1 (ID 3).
- **Keep `act` fast and non-blocking.** All machines share the runtime thread and run one after the other. Don't sleep, block on I/O or wait for a device. Send a request in one tick and pick up the answer in a later one, as the laser does.
- **Don't panic.** A panic in `build`, `act` or a command ends the runtime thread and stops every machine. Return an `ActError` instead.
- **Write through config and commands, read through events.** The UI changes a machine only with mutations, which become config writes, commands or subscriptions. It reads the machine only from the Socket.IO events.
- **Return the right `ActErrorImpact`:**

| Impact | Use when | Example |
|---|---|---|
| `Ignore` | The error doesn't affect operation. | |
| `Degraded` | The machine can go on with less capability. | Winder V2: tension arm reading failed. |
| `Irrecoverable` | The machine can't operate safely. The runtime removes it until the next restart. | Laser V1: serial I/O broke, or 3 requests in a row failed. |

## Further reading

- Runnable framework examples in [`examples/apps`](https://github.com/qitechgmbh/qitech_framework/tree/main/examples/apps): `beckhoff_el1002`, `beckhoff_el2004`, `beckhoff_el4008`, `wago_750_531`, `qitech_laser`, `xtrem_scale` and `debug`.
- Framework wiki: [Creating a Machine](https://github.com/qitechgmbh/qitech_framework/wiki/Creating-a-Machine), the framework side of a machine in more depth.
- [Architecture](Architecture): how the runtime, hub and UI fit together.
- [API](API): the REST and Socket.IO reference.
