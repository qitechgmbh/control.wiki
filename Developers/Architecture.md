QiTech Control is built from three repositories: the control repository holds the machines, the API and the operator UI, `qitech_framework` runs them, and `qitech_lib` talks to the hardware.

## Three layers

Each layer depends only on the layers below it. `qitech_lib` knows nothing about the framework or control, and the framework knows nothing about the concrete machines.

| Layer | Repository | What it owns |
|---|---|---|
| Control | [control](https://github.com/qitechgmbh/control) | `qitech_control`: startup ([`main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs)), the machines and their schemas, the REST and Socket.IO API, Modbus port assignments. `qitech_control_core`: controllers, converters, Ethernet bring-up. `electron/`: the operator UI. |
| Framework | [qitech_framework](https://github.com/qitechgmbh/qitech_framework) | The runtime (tick loop, requests, reports), the machine traits and macros (`Machine`, `MachineBuild`, `#[derive(Machine)]`, `#[machine_build]`), core types (identification, schema, report, session), the hub (session manager, actors, listeners) and the TUI. |
| Lib | [qitech_lib](https://github.com/qitechgmbh/qitech_lib) | `ethercat_hal`: the EtherCAT master, terminal drivers, typed IO and the EEPROM machine identity. `modbus`: Modbus RTU devices. `units`: physical quantities. |
| Hardware | | EtherCAT terminals and Modbus RTU devices such as the laser. |

```mermaid
flowchart TB
    subgraph CTRL["control"]
        UI["<a href='https://github.com/qitechgmbh/control/tree/master/electron'>electron</a><br/>operator UI"]:::frontend
        APP["<a href='https://github.com/qitechgmbh/control/tree/master/qitech_control/src'>qitech_control</a><br/>main.rs, api"]:::control
        MACH["<a href='https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines'>machines</a><br/>and schemas"]:::control
        CCORE["<a href='https://github.com/qitechgmbh/control/tree/master/qitech_control_core'>qitech_control_core</a><br/>controllers, converters"]:::control
    end
    subgraph FW["qitech_framework"]
        HUB["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_hub'>hub</a><br/>session, actors, listeners"]:::framework
        RT["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime'>runtime</a><br/>tick, requests, reports"]:::framework
        MT["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine'>machine traits</a><br/>and macros"]:::framework
        FC["<a href='https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_core'>qitech_framework_core</a><br/>schema, report, session"]:::framework
    end
    subgraph LIB["qitech_lib"]
        ECAT["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal'>ethercat_hal</a><br/>master, drivers, IO"]:::lib
        MB["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/modbus'>modbus</a><br/>RTU devices"]:::lib
        UN["<a href='https://github.com/qitechgmbh/qitech_lib/tree/main/units'>units</a>"]:::lib
    end
    HW["EtherCAT terminals<br/>Modbus RTU devices"]:::hardware

    UI -->|"REST + Socket.IO"| APP
    APP --> HUB
    APP --> RT
    APP --> MACH
    MACH --> MT
    MACH --> CCORE
    HUB --> FC
    RT --> FC
    RT --> ECAT
    RT --> MB
    MT --> UN
    ECAT --> HW
    MB --> HW

    classDef frontend fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef control fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef framework fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef lib fill:#ede9fe,stroke:#6d28d9,color:#4c1d95
    classDef hardware fill:#f1f5f9,stroke:#475569,color:#0f172a
```

**Source map**

| Component | Code |
|---|---|
| electron | [electron](https://github.com/qitechgmbh/control/tree/master/electron) |
| qitech_control | [qitech_control/src](https://github.com/qitechgmbh/control/tree/master/qitech_control/src) |
| machines | [qitech_control/src/machines](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines) |
| qitech_control_core | [qitech_control_core](https://github.com/qitechgmbh/control/tree/master/qitech_control_core) |
| hub | [qitech_framework_hub](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_hub) |
| runtime | [qitech_framework/src/runtime](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime) |
| machine traits | [qitech_framework/src/machine](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine) |
| qitech_framework_core | [qitech_framework_core](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_core) |
| ethercat_hal | [ethercat_hal](https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal) |
| modbus | [modbus](https://github.com/qitechgmbh/qitech_lib/tree/main/modbus) |
| units | [units](https://github.com/qitechgmbh/qitech_lib/tree/main/units) |

## Startup

[`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) does this, in order:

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

In hub mode, `main.rs` creates the `machines_dirty` channel, seeds the Modbus port list for the setup page, and builds a `HubConfiguration` with one listener, `SocketIODispatcher`, and one actor, `Server` (Axum on port 3001).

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

`Runtime::init` in the framework ([`runtime/init.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/init.rs)) then runs on the runtime thread:

1. **Handshake.** The runtime says hello to its controller (the hub) and sends each machine schema. Two schemas with the same vendor and machine ID stop the start (`DuplicateMachine`).
2. **EtherCAT discovery.** It tests every linked Ethernet interface, and retries every 2 s until one answers as an EtherCAT bus. Then it starts the master, requests PRE-OP, and reads each terminal's machine identity (machine, serial, role) from its EEPROM. Terminals without a driver in `ethercat_hal` are skipped with a warning.
3. **Modbus RTU.** Each bound device is looked up under `/dev/serial/by-path`, opened, and added to the hardware of its machine.
4. **Build machines.** For every machine identity found on the hardware, it calls that type's `MachineBuild::build`. A failed build skips only that machine.
5. **Go to OP.** It requests OP and waits until all terminals are operational.
6. **Announce and run.** It reports the build results, sends the first full report, and enters the tick loop.

The set of machines is fixed at startup. A terminal or device that appears later is only picked up after a restart.

## One runtime tick

The runtime thread runs `Runtime::tick` in a loop ([`runtime/mod.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/mod.rs)):

```mermaid
sequenceDiagram
    participant BUS as EtherCAT loop
    participant RT as Runtime thread
    participant M as Machines
    participant HUB as Hub
    RT->>RT: stop if the EtherCAT thread has ended
    BUS-->>RT: latest input image
    RT->>RT: decode inputs into each terminal driver
    HUB-->>RT: up to 10 requests
    RT->>M: apply config writes and commands
    RT->>M: act dt for each machine
    RT->>RT: sync property caches
    RT->>BUS: encode outputs into the output mailbox
    RT-->>HUB: RuntimeReport, if 1/32 s has passed
    RT->>RT: sleep for the rest of the 100 µs period
```

| Value | Setting | Where |
|---|---|---|
| 100 µs | Runtime tick period (`cycle_period`, framework default; control doesn't change it) | [`runtime/types.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/types.rs) |
| 10 | Requests handled per tick (`requests_per_cycle_max`) | `main.rs` |
| 1/32 s | Report interval (`export_interval`) | `main.rs` |
| 1 ms | EtherCAT bus cycle | `main.rs` |

The runtime tick and the bus cycle are not locked together. The tick reads the newest input image from a lock-free triple buffer. It hands outputs to the bus loop through a one-slot mailbox. If the bus loop hasn't taken the previous output image yet, the tick skips the output step. `act` gets `dt`, the measured time since the previous tick, not a fixed step.

A report carries the config and state property changes, a snapshot of every measurement, command and event records, runtime events such as a removed machine, and the responses to the requests handled since the last report.

## From runtime to the UI

```mermaid
sequenceDiagram
    participant RT as Runtime thread
    participant SM as Hub session manager
    participant D as SocketIODispatcher
    participant NS as MachineNamespaceManager
    participant A as Legacy adapter
    participant UI as Electron UI
    RT->>SM: RuntimeReport every 1/32 s
    SM->>D: on_report_received
    D->>NS: update with the report and the dirty machines
    NS->>NS: update the cached machine values
    NS->>A: init_state_event, if a state or config value changed
    A-->>NS: StateEvent data
    NS->>A: init_measurements_event
    A-->>NS: LiveValuesEvent data
    NS->>UI: event on the machine namespace
```

- The hub's session manager passes every report to its listeners and to the transaction manager ([`session_manager.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework_hub/src/session_manager.rs)).
- `SocketIODispatcher` ([`dispatcher.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/socketio/dispatcher.rs)) also handles the init events. The EtherCAT state and the device list go to the `/main` namespace. Each build result, success or error, adds the machine to the `/main` machine list and registers its namespace `/machine/{vendor}/{machine}/{serial}`.
- `MachineNamespaceManager` ([`machine_namespace.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/socketio/machine_namespace.rs)) keeps the latest value of every config property, state property and measurement per machine.
- The machine's legacy adapter ([`adapter/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api/legacy/adapter)) turns that cache into the JSON the UI expects. A `StateEvent` goes out when a property changed, a socket connected or a mutation arrived. A `LiveValuesEvent` goes out with every report.
- Both are emitted as the Socket.IO event `"event"` with `{name, data, ts}`, encoded with msgpack. See [API](API#socketio).

## From the UI to a machine

```mermaid
sequenceDiagram
    participant UI as Electron UI
    participant H as machine_mutate handler
    participant A as Legacy adapter
    participant D as SocketIODispatcher
    participant TM as Transaction manager
    participant RT as Runtime thread
    UI->>H: POST /api/v1/machine/mutate
    H->>A: convert_request
    A-->>H: list of RuntimeRequestKind
    H->>D: machine ident on machines_dirty
    H->>TM: ActorContext send_request
    TM->>RT: RuntimeRequest with a request_id
    RT->>RT: apply the write or command in the next tick
    RT-->>TM: response in the next RuntimeReport
    TM-->>H: Ok or RuntimeRequestError
    H-->>UI: success or error
    D->>UI: fresh StateEvent on the next report
```

- The body is `{machine_identification_unique, data}`. The adapter's `convert_request` turns `data`, a legacy mutation such as `{"SetTargetDiameter": 1.8}`, into one or more `SetConfigProperty`, `ExecuteCommand` or `SubscribeMachine` requests ([`machine_mutate.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/api/legacy/v1/machine_mutate.rs)).
- The handler sends the requests one after the other and stops at the first error.
- The transaction manager numbers each request and resolves it when a report carries its response ([`transaction_manager.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework_hub/src/transaction_manager.rs)). A mutation therefore answers within about one report interval.
- The `machines_dirty` channel makes the dispatcher send a fresh `StateEvent` on the next report, even when the write was rejected or changed nothing. The UI then shows the real value again.
- The request reference is in [API](API#rest-api).

## Threads and real-time

In hub mode the process has these threads:

| Thread | Started by | Runs | Scheduling |
|---|---|---|---|
| Tokio runtime (main thread and workers) | `#[tokio::main]` in `main.rs` | The hub: session manager, transaction manager, the `Server` actor with Axum and Socket.IO | Normal, not pinned |
| Runtime thread | `run_with_hub` in the framework's [`lib.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/lib.rs) | `Runtime::init`, then the tick loop: `act()` for all machines | Normal, not pinned, no real-time priority |
| `EthercatStateMachine` | `ethercat_hal::init_ethercat` | The EtherCAT state machine; in OP the 1 ms bus loop | In OP: `SCHED_FIFO` priority 99, pinned to core 3, memory locked on Linux |
| `EthercatTxRxThread` | The state machine, when leaving INIT | ethercrab frame TX/RX, io_uring on Linux | `SCHED_FIFO` priority 50, pinned to core 3; pins the NIC's IRQ to core 3 |

The real-time settings come from `RtOptimizationConfig` in [`main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) and are applied by `ethercat_hal` ([`controller.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/controller.rs)):

| Field | Value |
|---|---|
| `ethercat_loop_thread_core` / `_priority` | 3 / 99 |
| `ethercat_io_thread_core` / `_priority` | 3 / 50 |
| `pin_irq_core` | `Some(3)` |
| `lock_memory` | `true` on Linux (`mlockall`) |

The threads only talk through buffers and channels. The runtime thread exchanges process images with the EtherCAT loop without locks: a triple buffer for inputs and an atomic one-slot mailbox for outputs. It exchanges reports and requests with the hub through a pair of in-process channels with 64 slots each (`session::mpsc(64)`).

On the machine, [`nixos/os/configuration.nix`](https://github.com/qitechgmbh/control/blob/master/nixos/os/configuration.nix) boots the kernel with `preempt=full`, `isolcpus=2,3`, `nohz_full=2,3` and `rcu_nocbs=2,3`. The scheduler doesn't place unpinned threads on isolated cores, so the runtime thread and the Tokio threads run on the other cores. The service `qitech-control-server` ([`nixos/modules/qitech.nix`](https://github.com/qitechgmbh/control/blob/master/nixos/modules/qitech.nix)) gets `CAP_SYS_NICE`, `CAP_IPC_LOCK`, `CAP_NET_RAW`, `CAP_NET_ADMIN` and write access to `/proc/irq`, which the settings above need.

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

The Winder V2 uses this for the adaptive puller: when the operator picks a laser as reference machine, the winder's adapter sends `SubscribeMachine`. The winder then takes the laser's `diameter` measurement and `diameter.target` config ([`winder_v2/mod.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/machines/winder_v2/mod.rs)). A handle is only valid while its subscription lives. Reading it after the subscription was removed panics.

## Frontend stack

The operator UI in [`electron/`](https://github.com/qitechgmbh/control/tree/master/electron) is an Electron app:

| Part | Library |
|---|---|
| UI | React, TypeScript, built with Vite |
| Routing | TanStack Router |
| Styling | Tailwind CSS, shadcn/ui on Radix UI |
| Validation | Zod schemas for every Socket.IO event and mutation |
| Live data | socket.io-client with the msgpack parser |
| State | Zustand stores, Immer |
| Charts | uPlot |

It reads live data over Socket.IO and writes through REST mutations. Details: [Frontend](Frontend).

## Where to find things

| What | Where |
|---|---|
| Startup, runtime and hub configuration | [control `qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) |
| Machines | [control `qitech_control/src/machines`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/machines) |
| Machine schemas | [control `qitech_control/schemas`](https://github.com/qitechgmbh/control/tree/master/qitech_control/schemas) |
| REST, Socket.IO, legacy adapters | [control `qitech_control/src/api`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/api) |
| Modbus port assignments and discovery | [control `qitech_control/src/modbus`](https://github.com/qitechgmbh/control/tree/master/qitech_control/src/modbus) |
| Controllers and converters | [control `qitech_control_core/src`](https://github.com/qitechgmbh/control/tree/master/qitech_control_core/src) |
| Operator UI | [control `electron/src`](https://github.com/qitechgmbh/control/tree/master/electron/src) |
| OS image and service | [control `nixos`](https://github.com/qitechgmbh/control/tree/master/nixos) |
| Runtime: tick, init, requests | [framework `qitech_framework/src/runtime`](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/runtime) |
| Machine traits, build context, properties | [framework `qitech_framework/src/machine`](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework/src/machine) |
| Macros | [framework `qitech_framework_macros/src/lib.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework_macros/src/lib.rs) |
| Schema parser, report, session protocol | [framework `qitech_framework_core/src`](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_core/src) |
| Hub | [framework `qitech_framework_hub/src`](https://github.com/qitechgmbh/qitech_framework/tree/main/qitech_framework_hub/src) |
| Runnable examples | [framework `examples/apps`](https://github.com/qitechgmbh/qitech_framework/tree/main/examples/apps) |
| EtherCAT master, terminal drivers | [lib `ethercat_hal/src`](https://github.com/qitechgmbh/qitech_lib/tree/main/ethercat_hal/src) |
| Modbus RTU devices | [lib `modbus`](https://github.com/qitechgmbh/qitech_lib/tree/main/modbus) |
| Units | [lib `units`](https://github.com/qitechgmbh/qitech_lib/tree/main/units) |
