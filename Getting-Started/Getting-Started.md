This page gets a developer from a fresh clone to a running QiTech Control backend and operator UI.

## Prerequisites

The easiest route is [Nix](https://nixos.org/download/) with [flakes](https://nixos.wiki/wiki/Flakes) enabled. The repository's dev shell ([`flake.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/flake.nix)) provides everything else:

| Tool | Provided by the dev shell |
|---|---|
| Rust | `cargo`, `rustc`, `rustfmt`, `rust-analyzer` from the pinned nixpkgs |
| Node.js | `nodejs_24` |
| Electron | `electron` from nixpkgs (the npm download is skipped) |
| System libraries | `pkg-config`, `libudev-zero`, `libpcap` |
| Other | `lldb`, `nixfmt`, `nixd` |

Without Nix, install these yourself:

- Rust via [rustup](https://rustup.rs/). [`rust-toolchain.toml`](https://github.com/qitechgmbh/control/blob/jse-control-v2/rust-toolchain.toml) pins **1.90.0** with `rustfmt`, `clippy` and `rust-analyzer`; rustup picks it up automatically.
- Node.js **24** and npm.
- On Linux: `pkg-config` and the udev development headers (the serial-port crate needs them).

## Get the code

```bash
git clone https://github.com/qitechgmbh/control.git
cd control
nix develop
```

`nix develop` opens a shell with the toolchain and prints the Rust and Node versions. Run it in every terminal you work in, or let [direnv](https://direnv.net/) do it: the repository ships an `.envrc` with `use flake`, so `direnv allow` once and the shell loads whenever you `cd` into the repository.

## Run the backend

The backend is the `qitech_control` crate:

```bash
cargo run -p qitech_control
```

It serves the REST API and Socket.IO on port **3001** (all interfaces) and waits for an EtherCAT bus: every 2 s it tests the wired network interfaces until one answers. Machines are only built after that (see [Running without hardware](#running-without-hardware)).

**Permissions.** On Linux the backend needs root or these capabilities, which the NixOS service grants on a panel:

| Capability | Needed for |
|---|---|
| `CAP_NET_ADMIN` | Setting every `en*`/`eth*` interface up at startup ([`interface.rs`](https://github.com/qitechgmbh/control/blob/jse-control-v2/qitech_control_core/src/interface.rs)) |
| `CAP_NET_RAW` | Raw EtherCAT frames |
| `CAP_SYS_NICE` | Real-time priority for the EtherCAT threads |
| `CAP_IPC_LOCK` | Locking memory (`mlockall`) |
| `CAP_DAC_OVERRIDE` | Writing `/proc/irq` to pin the NIC interrupt |

A missing priority or interrupt pinning only prints a warning, but if memory locking fails the EtherCAT loop stops as soon as the bus reaches OP. Build as your user and run the binary with `sudo`, so `target/` doesn't end up owned by root:

```bash
cargo build -p qitech_control
sudo -E ./target/debug/qitech_control
```

**Environment variables** read by the backend:

| Variable | Effect |
|---|---|
| `ETHERCAT_ENABLED=false` | Skip EtherCAT entirely. Any other value, or unset: EtherCAT on. |
| `CONTROL_MODE` | Unset: normal server with REST and Socket.IO on port 3001. `TUI`: the runtime in a terminal UI, no server. `DEBUG`: the runtime without server or UI; it prints its session messages to stdout. |
| `STATE_DIRECTORY` | Directory for state files such as `modbus_assignments.json`. Falls back to `XDG_STATE_HOME`, then `HOME`. On a panel systemd sets it to `/var/lib/qitech`. |

See [Logging](Logging) for log output.

## Run the frontend

In a second terminal (also inside `nix develop`):

```bash
cd electron
npm install
npm start
```

`npm start` runs the app through the Vite dev server. It connects to the backend at `http://localhost:3001`, so start the backend first or leave the app open until it connects.

## Running without hardware

There is no mock or simulation mode. Machines only exist when the backend finds their hardware:

| Setup | What happens |
|---|---|
| Nothing connected, EtherCAT on (default) | The API answers, but the runtime keeps waiting for an EtherCAT bus and builds no machines at all. The log repeats `no interface found, retrying` every 2 s. |
| `ETHERCAT_ENABLED=false` | Backend and UI start, no machines appear. Good for UI work that doesn't need live machine data. |
| `ETHERCAT_ENABLED=false` and a USB–RS485 adapter | A laser (Laser V1) assigned in **Setup → Modbus** runs without EtherCAT hardware. |
| One EK1100 with a few terminals | The full identification and machine flow for the machine those terminals belong to. |

The real-time settings (SCHED_FIFO priorities, io_uring, interrupt pinning, memory locking) only exist on Linux. The backend also builds on macOS; use `ETHERCAT_ENABLED=false` there for UI work.

## Developing on a panel

A panel runs QiTech OS (NixOS), so `git`, `nix develop` and the whole toolchain work there too:

```bash
git clone https://github.com/qitechgmbh/control.git
cd control
nix develop
sudo systemctl stop qitech-control-server   # free port 3001 and the EtherCAT port
```

Then run the backend as above. `sudo systemctl start qitech-control-server` (or a reboot) brings the installed version back. To install your branch as the panel's system instead, see [Installation and updates](Installation-and-Updates).

## Where to go next

- [Hardware setup](Hardware-Setup): what to connect and how control finds it.
- [Identification](Identification): how terminals become machines.
- [Adding a machine](Adding-A-Machine): write your own machine.
- [Architecture](Architecture): how backend, framework and lib fit together.
- [Contributing](Contributing): branches, reviews and code style.
