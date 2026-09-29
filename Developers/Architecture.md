QiTech Control is built from three repositories: the control repository holds the machines, the API and the operator UI, `qitech_framework` runs them, and `qitech_lib` talks to the hardware.

## Three layers

Each layer depends only on the layers below it. `qitech_lib` knows nothing about the framework or control, and the framework knows nothing about the concrete machines.

| Layer | Repository | What it owns |
|---|---|---|
| Control | [control](https://github.com/qitechgmbh/control) | `qitech_control`: startup ([`main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs)), the machines and their schemas, the REST and Socket.IO API, Modbus port assignments. `qitech_control_core`: controllers, converters, Ethernet bring-up. `electron/`: the operator UI. |
| Framework | [qitech_framework](https://github.com/qitechgmbh/qitech_framework) | The runtime (tick loop, requests, reports), the machine traits and macros (`Machine`, `MachineBuild`, `#[derive(Machine)]`, `#[machine_build]`), core types (identification, schema, report, session), the hub (session manager, actors, listeners) and the TUI. |
| Lib | [qitech_lib](https://github.com/qitechgmbh/qitech_lib) | `ethercat_hal`: the EtherCAT master, terminal drivers, typed IO and the EEPROM machine identity. `modbus`: Modbus RTU devices. `units`: physical quantities. |
| Hardware | | EtherCAT terminals and Modbus RTU devices such as the laser. |

```mermaid
flowchart TB
    subgraph CTRL["control"]
        UI["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/electron'>electron</a><br/>operator UI"]:::frontend
        API["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/api'>qitech_control api</a><br/>REST and Socket.IO server"]:::control
        MACH["<a href='https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/machines'>machines</a><br/>business logic and schemas"]:::control
    end
    subgraph FW["qitech_framework"]
        HUB["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_hub'>hub</a><br/>session, actors, listeners"]:::framework
        RT["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime'>runtime</a><br/>tick, requests, reports"]:::framework
    end
    subgraph LIB["qitech_lib"]
        ECAT["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal'>ethercat_hal</a><br/>master, drivers, IO"]:::lib
        MB["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/modbus'>modbus</a><br/>RTU devices"]:::lib
    end
    subgraph HWG["hardware"]
        TERM["EtherCAT terminals"]:::hardware
        DEV["Modbus RTU devices"]:::hardware
    end

    UI <-->|"REST + Socket.IO"| API
    API <-->|"requests, reports"| HUB
    HUB <-->|"requests, reports"| RT
    MACH <-->|"act, properties"| RT
    RT <-->|"inputs, outputs"| ECAT
    RT <-->|"commands, readings"| MB
    ECAT <-->|"EtherCAT"| TERM
    MB <-->|"USB-RS485"| DEV

    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

The diagram follows a message from the operator UI to the hardware and back. The libraries from the table (`qitech_control_core`, the machine traits and macros, `qitech_framework_core` and `units`) aren't drawn.

How data moves at runtime:

- **Operator to machine.** The UI sends a change as a REST mutation. The API turns it into requests for the runtime, which applies them in its next tick. The mutation gets its answer with the next report, so within about 1/32 s.
- **Machine to operator.** The runtime runs every machine's `act` every 100 µs and sends a report to the hub every 1/32 s. The API turns each report into Socket.IO events for the UI.
- **Machine to hardware.** The runtime swaps inputs and outputs with the EtherCAT loop, which runs the bus every 1 ms.

The endpoints and events are in [API](API).

## Startup

[`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs) does this, in order:

1. **Bring up the network.** `interface::bring_up_all_ethernet()` from `qitech_control_core` sets every interface named `en*` or `eth*` up, so the EtherCAT scan can find the bus.
2. **Configure the runtime.** `RuntimeConfiguration::new()` with at most 10 requests per tick, a report every 1/32 s, and one `.machine::<T>()` per machine type: `AquapathV1`, `WinderV1_Regular`, `WinderV1_7031_Spool`, `ExtruderV1`, `ExtruderV2` and `LaserV1`.
3. **Bind Modbus RTU devices.** For every stored port assignment (`modbus::assignments::read()`), a `LaserV1` assignment adds `.modbus_rtu_device::<LaserDevice>(port, machine, slave_id, None)`. Assignments for other machines only log a warning.
4. **Enable EtherCAT** with `ETHERCAT_CONFIG`, unless `ETHERCAT_ENABLED=false`.
5. **Pick the controller** from `CONTROL_MODE`:

| `CONTROL_MODE` | Function | What runs |
|---|---|---|
| unset or any other value | `run_with_hub` | Runtime thread plus the hub with the REST and Socket.IO server. This is the production mode. |
| `TUI` | `run_with_tui` | Runtime thread plus the framework's terminal UI as controller. |
| `DEBUG` | `run_debug` | The runtime alone on the current thread, with a debug session that prints every message. |

The EtherCAT configuration in `main.rs`:

| Setting | Value |
|---|---|
| Bus cycle (`target_cycle_time_us`) | 1000 µs |
| DC `sync0_period` / `sync0_shift` | 1 ms / 500 µs |
| DC `start_delay` | 100 ms |
| DC `target_dc_tick` | 500 cycles of DC settling in PRE-OP before SAFE-OP |
| TX/RX | io_uring on Linux (`MasterTxRxConfig::TxRxIoUring`) |
| Real-time options | see [Threads and real-time](#threads-and-real-time) |
| Interface scan interval | 2 s |

The framework's runtime then finds the EtherCAT bus, reads each terminal's machine identity from its EEPROM, opens the bound Modbus devices, builds one machine per identity found and brings the bus to OP. A failed build skips only that machine. The set of machines is fixed at startup. A terminal or device that appears later is only picked up after a restart.

## Threads and real-time

In hub mode the process has these threads. The real-time settings come from `RtOptimizationConfig` in [`main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs).

| Thread | Started by | Runs | Scheduling |
|---|---|---|---|
| Tokio runtime (main thread and workers) | `#[tokio::main]` in `main.rs` | The hub: session manager, transaction manager, the `Server` actor with Axum and Socket.IO | Normal, not pinned |
| Runtime thread | `run_with_hub` in the framework's [`lib.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/lib.rs) | `Runtime::init`, then the tick loop: `act()` for all machines | Normal, not pinned, no real-time priority |
| `EthercatStateMachine` | `ethercat_hal::init_ethercat` | The EtherCAT state machine; in OP the 1 ms bus loop | In OP: `SCHED_FIFO` priority 99, pinned to core 3, memory locked on Linux |
| `EthercatTxRxThread` | The state machine, when leaving INIT | ethercrab frame TX/RX, io_uring on Linux | `SCHED_FIFO` priority 50, pinned to core 3; pins the NIC's IRQ to core 3 |

On the machine, [`nixos/os/configuration.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/configuration.nix) boots the kernel with `preempt=full`, `isolcpus=2,3`, `nohz_full=2,3` and `rcu_nocbs=2,3`. The scheduler doesn't place unpinned threads on isolated cores, so the runtime thread and the Tokio threads run on the other cores. The service `qitech-control-server` ([`nixos/modules/qitech.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/modules/qitech.nix)) gets `CAP_SYS_NICE`, `CAP_IPC_LOCK`, `CAP_NET_RAW`, `CAP_NET_ADMIN` and write access to `/proc/irq`, which the settings above need.

Without these rights, setting the priority fails with a printed warning and the thread keeps running at normal priority. A failed `mlockall` ends the EtherCAT loop. On macOS the priority, IRQ pinning and memory locking are skipped, and TX/RX uses ethercrab's portable task.

More: [Performance-Stability](Performance-Stability) and the lib wiki's [Real-Time Setup](https://github.com/qitechgmbh/qitech_lib/wiki/Real%E2%80%90Time%E2%80%90Setup).

## Errors and isolation

`Machine::act(dt)` returns an `ActResult`. An error carries an `ActErrorKind` (`HardwareFault`, `ConstraintViolation` or `Custom`) and an `ActErrorImpact`:

| Impact | What the runtime does |
|---|---|
| `Ignore` | Keeps calling the machine. |
| `Degraded` | Keeps calling the machine. |
| `Irrecoverable` | Removes the machine and records `RemovedMachine` in the report. The dispatcher then drops its namespace, disconnects its sockets and removes it from the `/main` machine list. The other machines keep running. |

Other failures:

- **Build error.** If `MachineBuild::build` fails, for example because a device role is missing, that machine isn't created. The `/main` machine list shows it with the error. A machine identity on the hardware with no registered type fails with `MachineTypeNotRegistered` and doesn't appear in the list.
- **EtherCAT loop ended.** Every tick first checks whether the `EthercatStateMachine` thread has finished. If it has, the runtime stops with `EtherCATControllerDied`, and the runtime thread ends.
- **Panic in a machine.** A panic in `act`, `build` or a command ends the runtime thread, and with it all machines.
- **Controller session lost.** A runtime has exactly one controller session and doesn't reconnect: losing the session ends the runtime ([framework runtime docs](https://github.com/qitechgmbh/qitech_framework/blob/main/docs/architecture/runtime.md)). When the runtime thread ends for any reason, the hub calls `on_runtime_disconnected`, and the UI shows "Runtime disconnected, please refresh the page to reconnect". The in-process session can't be set up again, so recovery needs a restart of `qitech-control-server`.

## Machine-to-machine data

A machine can read another machine's properties through a subscription ([`subscribe.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/machine/subscribe.rs)).

1. A `SubscribeMachine { provider, subscriber }` request reaches the runtime.
2. The runtime calls the subscriber's `Machine::subscribe(ctx)`. There the machine takes `RemoteProperty<T>` handles with `ctx.config`, `ctx.state` or `ctx.measurement`.
3. In `act`, the machine reads them with `get()` or `get_as::<unit>()`. The values come from the cache that is synced at the end of every tick, so they are one tick old.

The Winder V2 uses this for the adaptive puller: when the operator picks a laser as reference machine, the winder's adapter sends `SubscribeMachine`. The winder then takes the laser's `diameter` measurement and `diameter.target` config ([`winder_v2/mod.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/machines/winder_v2/mod.rs)). A handle is only valid while its subscription lives. Reading it after the subscription was removed panics.

## Frontend

The operator UI in [`electron/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron) is an Electron app with React. It reads live data over Socket.IO and writes through REST mutations. Its stack and layout are on [Frontend](Frontend).

## Where to find things

| What | Where |
|---|---|
| Startup, runtime and hub configuration | [control `qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs) |
| Machines | [control `qitech_control/src/machines`](https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/machines) |
| Machine schemas | [control `qitech_control/schemas`](https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/schemas) |
| REST, Socket.IO, legacy adapters | [control `qitech_control/src/api`](https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/api) |
| Modbus port assignments and discovery | [control `qitech_control/src/modbus`](https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control/src/modbus) |
| Controllers and converters | [control `qitech_control_core/src`](https://github.com/qitechgmbh/control/tree/jse-control-v2/qitech_control_core/src) |
| Operator UI | [control `electron/src`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron/src) |
| OS image and service | [control `nixos`](https://github.com/qitechgmbh/control/tree/jse-control-v2/nixos) |
| Runtime, hub, machine traits | [qitech_framework](https://github.com/qitechgmbh/qitech_framework) and its [wiki](https://github.com/qitechgmbh/qitech_framework/wiki) |
| EtherCAT, Modbus, units | [qitech_lib](https://github.com/qitechgmbh/qitech_lib) and its [wiki](https://github.com/qitechgmbh/qitech_lib/wiki) |
