This page lists the timing, thread and kernel settings that keep QiTech Control's EtherCAT bus deterministic, with the exact values from the code.

The thread model is on [Architecture](Architecture#threads-and-real-time); the internals of the EtherCAT layer are on the lib wiki's [Real-Time Setup](https://github.com/qitechgmbh/qitech_lib/wiki/Real%E2%80%90Time%E2%80%90Setup) page.

## Timing

Set in `ETHERCAT_CONFIG` and `RuntimeConfiguration` in [`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control/src/main.rs):

| Setting | Value | Meaning |
|---|---|---|
| `target_cycle_time_us` | `1000` | EtherCAT bus cycle: 1 ms |
| `DcConfiguration.sync0_period` | 1 ms | Distributed-clock SYNC0 pulse, once per cycle |
| `DcConfiguration.sync0_shift` | 500 µs | SYNC0 shifted by half a cycle |
| `DcConfiguration.start_delay` | 100 ms | Delay before the first SYNC0 pulse |
| `DcConfiguration.target_dc_tick` | `500` | Cycles the bus runs in PRE-OP with distributed clocks before it switches to SAFE-OP (lib default 300) |
| `op_ramp_grace_cycles` | `10000` | If not all terminals reach OP within 10 000 cycles (10 s), the lib logs the failed OP ramp and EtherCAT start-up fails |
| `tx_rx_config` | `MasterTxRxConfig::TxRxIoUring` | Currently ignored by the lib: on Linux it always sends and receives through io_uring |
| `wkc_mismatch_threshold` | `5` | Declared, but not read by the lib yet |
| `interface_scan_interval` | 2 s | How often the runtime retries the search for an EtherCAT interface |
| `requests_per_cycle_max` | `10` | API requests (mutations) the runtime handles per runtime cycle |
| `export_interval` | 1/32 s | How often machine state is exported to the API (about 31 ms) |

Control keeps the framework's default runtime cycle ([`runtime/types.rs`](https://github.com/qitechgmbh/qitech_framework/blob/main/qitech_framework/src/runtime/types.rs)): `cycle_period` **100 µs**. Each runtime cycle copies the EtherCAT inputs, handles requests, calls every machine's `act()`, writes the outputs, exports if due and sleeps for the rest of the period.

In OP the lib aligns each bus cycle to the distributed-clock system time with a PI controller and sends the frame half a cycle after SYNC0 ([`controller.rs`](https://github.com/qitechgmbh/qitech_lib/blob/main/ethercat_hal/src/controller.rs)). The lib also sets ethercrab's timeouts; control doesn't change them:

| ethercrab setting | Value |
|---|---|
| `state_transition` | 20 s |
| `pdu` | 30 ms |
| `eeprom` | 100 ms |
| `mailbox_echo` / `mailbox_response` | 100 ms / 1 s |
| `wait_loop_delay` | 0 |
| `retry_behaviour` | `RetryBehaviour::Count(0)`: no retries |
| `dc_static_sync_iterations` | 10 000 |

## Threads, cores and priorities

`RtOptimizationConfig` in `main.rs`:

| Field | Value |
|---|---|
| `ethercat_loop_thread_core` / `_priority` | core **3**, `SCHED_FIFO` priority **99** |
| `ethercat_io_thread_core` / `_priority` | core **3**, `SCHED_FIFO` priority **50** (thread `EthercatTxRxThread`) |
| `pin_irq_core` | `Some(3)`: the EtherCAT NIC's interrupt is moved to core 3 (writes `/proc/irq`) |
| `lock_memory` | `true` on Linux: `mlockall` keeps all process memory in RAM |

Together with the kernel parameters below, this gives the following placement on a panel:

| Core | What runs there |
|---|---|
| 0, 1 | Everything that isn't pinned: the framework runtime thread (every machine's `act()`), the tokio threads of the API, the Electron app and the desktop |
| 2 | Nothing. The core is isolated, but control pins nothing to it. |
| 3 | EtherCAT loop thread, EtherCAT IO thread and the NIC interrupt |

The runtime thread has no real-time priority and no pinning. With `isolcpus=2,3` the kernel never schedules unpinned threads on cores 2 or 3, so it shares cores 0 and 1 with the rest of the system.

If a setting can't be applied, the lib reacts differently:

| Failure | Result |
|---|---|
| Real-time priority | Warning `Failed to set RT priority: … (Are you root / using sudo?)`, the thread keeps running |
| IRQ pinning | Warning `set_irq_affinity failed performance may be degraded` |
| `mlockall` | Error: the EtherCAT loop stops when the bus reaches OP |

## Kernel

QiTech OS runs `linuxPackages_6_18` with these latency-related parameters (full list on [NixOS](NixOS#kernel)):

| Parameter | Effect |
|---|---|
| `preempt=full` | Full kernel preemption |
| `isolcpus=2,3` | Cores 2 and 3 get no tasks from the scheduler; only pinned threads run there |
| `nohz_full=2,3` | No periodic tick on those cores while one task runs |
| `rcu_nocbs=2,3` | RCU callbacks run elsewhere |
| `pcie_aspm=off`, `intel_iommu=off` | No PCIe link power saving and no IOMMU in the NIC path |
| `nmi_watchdog=0` | No NMI watchdog interrupts |
| `usbcore.autosuspend=-1` | USB devices (serial adapters) never suspend |

The CPU frequency governor is `performance`, sleep and suspend are disabled, and the service's capabilities (`CAP_SYS_NICE`, `CAP_IPC_LOCK`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_DAC_OVERRIDE`) allow the priorities, memory locking and IRQ pinning above.

## Development machines

Off a panel the same settings apply, but without isolated cores other processes share core 3 with the EtherCAT threads, so expect more jitter. Run the backend as root or with the capabilities above ([Getting started](Getting-Started#run-the-backend)); otherwise memory locking fails and EtherCAT stops. On other systems than Linux the lib skips real-time scheduling and uses ethercrab's portable TX/RX task instead of io_uring.
