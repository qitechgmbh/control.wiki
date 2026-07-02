# Getting Started

This guide sets up a development environment, runs QiTech Control with and without hardware, and outlines deploying it to a device.

## Prerequisites

The only prerequisite is [Nix](https://nixos.org/) with flakes enabled. Everything else — the right Rust and Node versions, Electron, and the required system libraries — is provided by the project's development shell, so you do not install them yourself.

## Get the code

```bash
git clone https://github.com/qitechgmbh/control.git
cd control
nix develop
```

`nix develop` drops you into a shell with the full toolchain (Rust, Node 22, Electron, and the system libraries the build needs). Run it once in each terminal you work in.

## Run it

The backend and the frontend are two separate processes, so start them in **two separate terminals** — each inside `nix develop`.

**Backend — mock mode (no hardware).** The `mock` feature runs the backend with no machine connected, which is all you need to develop the interface and the machine logic:

```bash
cargo run -p qitech_control --features mock
```

**Frontend.** In the `electron/` directory:

```bash
cd electron
npm install
npm start
```

`npm start` builds and launches the Electron application, which connects to the running backend.

## Running against real hardware

Talking to EtherCAT hardware requires elevated network capabilities on the host. On a deployed device these are granted automatically by the QiTech NixOS module (see below), so the system runs against real terminals out of the box.

## Install on a device

In production, QiTech Control runs as a NixOS system defined under `nixos/`. The QiTech NixOS module configures the real-time kernel, the runtime, and the network capabilities the EtherCAT stack needs. An installer image is built with `nixos-build-iso.sh`, and a device is provisioned with `nixos-install.sh` and `nixos-setup.sh`.

For a step-by-step walkthrough of installing on a device, watch the video guide:

[![Install walkthrough](https://img.youtube.com/vi/7b6CcfBpeEk/maxresdefault.jpg)](https://www.youtube.com/watch?v=7b6CcfBpeEk&t=644s)

# Configure the Kernel (e.g. for Release Mode)

To achieve minimal latency when working with low-level protocols,
the control server assumes that the Linux kernel has real-time preemption enabled
and that certain cores are not being used by any other process.
Two threads inside the control server, one for EtherCAT communication and the other for general computations regarding the machines logic,
are being allocated to run isolated on the cores with ID 2 and 3 respectively.

Real-time preemption is part of the mainline Linux kernel.
The following kernel parameter can be used to enable it:
```
    preempt=full # Enable Real-Time Preemption.

    pcie_aspm=off # Disable PCIe power management for NICs.
    usbcore.autosuspend=-1 # Disable automatic suspend for USB connectors.

    isolcpus=2,3 # Isolate cpus 2 and 3 from scheduler for better latency, 2 runs EtherCAT protocol and 3 runs control server's loop.
    nohz_full=2,3 # In this mode, the periodic scheduler tick is stopped when only one task is running, reducing kernel interruptions on those CPUs.
    rcu_nocbs=2,3 # Moves RCU (Read-Copy Update) callback processing away from CPUs 2 and 3.
```
Please refer to your boot-loader's or Linux-distro's documentation to see how these options can be passed to the kernel at boot.

# Working on NixOS

If you are using NixOS (or have an nix store installed), simply use the `nix develop` shell defined in `flake.nix`.
Build control server and front-end via
```
nix build .#server
nix build .#electron
```
to nix' internal caching.

You can also install QiTech Control as a `configuration.nix` via
```
git checkout dev-on-nixos
git rebase master # or whichever branch you wan't to work on
sudo ./nixos-install.sh
```
and provide your favorite editor via Home Manager. This also takes care of setting up the kernel correctly.
See our [NixOS Guide](NixOS) for details.
