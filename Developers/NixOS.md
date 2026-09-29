QiTech OS, the operating system on every panel, is a [NixOS](https://nixos.org/) system defined in the control repository; this page maps its Nix files and explains how to build it.

Installing and updating a panel is on [Installation and updates](Installation-and-Updates). The development shell is on [Getting started](Getting-Started).

## Why NixOS

- **One definition.** The kernel, its parameters, users, desktop, services and QiTech Control itself are declared in the repository. The same commit gives the same system on every panel.
- **Atomic updates.** An update builds the new system next to the old one. Only a successful build becomes bootable, so a failed update leaves the panel as it was.
- **Rollback.** Every installed version stays in the boot menu as a generation until it's deleted.
- **Any commit is installable.** Tags, branches and single commits can be installed and tested on real hardware, then rolled back.

## The Nix files

| File | Role |
|---|---|
| [`flake.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/flake.nix) | Entry point. Inputs: `nixpkgs` (`nixos-26.05`) and `home-manager` (`release-26.05`). Outputs: packages `server`, `electron` and `iso-x86_64`, the dev shell, the overlay `qitechPackages`, the module `nixosModules.qitech`, and the system `nixosConfigurations.nixos`. |
| [`nixos/os/configuration.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/configuration.nix) | The system: kernel and parameters, users, GNOME with autologin, NetworkManager, Caddy, firewall, installed packages, `QITECH_OS_*` variables. Enables `services.qitech`. |
| [`nixos/os/bare-metal.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/bare-metal.nix) | Used by `nixosConfigurations.nixos`: systemd-boot on EFI, plus `configuration.nix` and `/etc/nixos/hardware-configuration.nix` (or the CI stand-in when that file is missing). |
| [`nixos/os/iso.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/iso.nix) | The live/installer ISO: `configuration.nix` plus the NixOS installation-CD base, Calamares, and the **Install QiTech Control** desktop item that runs `nixos-setup.sh`. |
| [`nixos/os/home.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/home.nix) | Home Manager config of the `qitech` user: app autostart, dock, wallpaper, on-screen keyboard, no screen lock or sleep. |
| [`nixos/os/ci-hardware-configuration.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/ci-hardware-configuration.nix) | Placeholder hardware config so CI can evaluate the system. |
| [`nixos/modules/qitech.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/modules/qitech.nix) | The `services.qitech` module: service user, udev rules, the `qitech-control-server` systemd unit. |
| [`nixos/packages/server.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/packages/server.nix) | Builds the backend with `rustPlatform.buildRustPackage`; the binary is `bin/qitech_control`. |
| [`nixos/packages/electron.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/packages/electron.nix) | Builds the frontend with `buildNpmPackage` (Node.js 24) and creates the `qitech-control-electron` launcher and desktop entry. |
| [`nixos/gitInfo.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/gitInfo.nix) | Reads the `GIT_*` environment variables at evaluation time (hence `--impure`) for the version variables and boot labels. |
| [`nixos-install.sh`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos-install.sh), [`nixos/nixos-setup.sh`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/nixos-setup.sh), [`nixos/nixos-build-iso.sh`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/nixos-build-iso.sh) | Install or update from a clone, install from the ISO, build the ISO. All three export the `GIT_*` variables first. |

## The qitech service

`services.qitech` (in `nixos/modules/qitech.nix`) has these options; `configuration.nix` enables it with the defaults and `package = pkgs.qitechPackages.server`.

| Option | Default | Meaning |
|---|---|---|
| `enable` | `false` | Turn the service on. |
| `user`, `group` | `qitech-service` | System user and group the backend runs as. The user is in `realtime`, `plugdev`, `dialout` and `uucp`. |
| `package` | `pkgs.qitech-control-server` | Package providing `bin/qitech_control`. |
| `openFirewall` | `false` | Open TCP 443. `configuration.nix` opens 443 itself. |

The systemd unit `qitech-control-server`:

| Setting | Value |
|---|---|
| `ExecStart` | `<package>/bin/qitech_control` |
| Start and restart | At boot (`multi-user.target`, after `network.target`); `Restart=always`, 10 s delay |
| Capabilities | `CAP_NET_RAW CAP_IPC_LOCK CAP_NET_ADMIN CAP_SYS_NICE CAP_DAC_OVERRIDE` (bounding and ambient) |
| State | `StateDirectory=qitech`: systemd creates `/var/lib/qitech` and sets `STATE_DIRECTORY` |
| Writable paths | `/proc/irq` (for NIC interrupt pinning); `ProtectSystem=strict` otherwise |
| Environment | `RUST_LOG=info`, `RUST_BACKTRACE=full` |
| Logging | stdout and stderr to the journal, identifier `qitech-control-server` |

The module also adds udev rules that give the service group access to network and USB devices, and a polkit rule that lets the service user manage `dnsmasq.service`. PAM login limits (`rtprio 99`, unlimited `memlock`, `nice -20`) are set for the `realtime` group in `configuration.nix` and for the service user in the module. systemd services don't go through PAM, so the backend gets its real-time rights from `CAP_SYS_NICE` and `CAP_IPC_LOCK`.

## Kernel

`configuration.nix` uses `pkgs.linuxPackages_6_18` (ZFS and bcachefs support are switched off to avoid out-of-tree modules) with these parameters:

| Parameter | Purpose (from the config comments) |
|---|---|
| `preempt=full` | Full kernel preemption for lower latency |
| `isolcpus=2,3`, `nohz_full=2,3`, `rcu_nocbs=2,3` | Keep the scheduler, the periodic tick and RCU callbacks off cores 2 and 3 |
| `mitigation=off` | Meant to turn CPU vulnerability mitigations off. The kernel's parameter is spelled `mitigations=`, so this has no effect. |
| `intel_pstate=performance` | Intel CPU performance mode (per the config comment) |
| `transparent_hugepage=always`, `nmi_watchdog=0` | Memory and watchdog overhead |
| `pcie_aspm=off`, `intel_iommu=off` | No PCIe power saving, no IOMMU (NIC latency) |
| `usbcore.autosuspend=-1` | No USB autosuspend (serial adapters stay connected) |
| `panic=10`, `oops=panic` | Reboot 10 s after a kernel panic; treat an oops as a panic |
| `logo.nologo` | No boot logo |

Sysctls: `kernel.panic_on_oops=1`, `kernel.panic=10`, `vm.swappiness=10`, `kernel.sysrq=1`. The CPU governor is `performance` and sleep, suspend and hibernate are disabled. How control uses the isolated cores is on [Performance and stability](Performance-Stability).

## Building

Inside the repository:

| Command | Result |
|---|---|
| `nix build .#server` | `result/bin/qitech_control` |
| `nix build .#electron` | `result/bin/qitech-control-electron` |
| `./nixos/nixos-build-iso.sh` | `result/iso/*.iso` (runs `nix build -L --impure .#iso-x86_64`) |
| `nixos-rebuild build --flake .#nixos --impure` | The complete system, without installing it |

`server.nix` builds with 2 cargo jobs unless `CARGO_BUILD_JOBS` is set. On every push and pull request to `master` and `staging`, CI ([`nix.yml`](https://github.com/qitechgmbh/control/blob/jse-control-v2/.github/workflows/nix.yml)) builds the server, the app and the complete system, checks formatting with `nix fmt -- --fail-on-change` and runs `nix flake check --impure`. [`iso.yml`](https://github.com/qitechgmbh/control/blob/jse-control-v2/.github/workflows/iso.yml) builds the ISO on pushes to `master`, every Monday and on demand. Run `nix fmt` before you push.

Rust: [`rust-toolchain.toml`](https://github.com/qitechgmbh/control/blob/jse-control-v2/rust-toolchain.toml) pins 1.90.0 for rustup users. Nix builds and the dev shell use the Rust compiler of the pinned nixpkgs instead.

## Version information

The install scripts export `GIT_TIMESTAMP`, `GIT_COMMIT`, `GIT_URL`, `GIT_ABBREVIATION` (tag, else branch, else short commit) and `GIT_ABBREVIATION_ESCAPED`. `gitInfo.nix` turns them into system-wide variables, which the UI shows under **Setup → Update**:

| Variable | Content |
|---|---|
| `QITECH_OS` | `true` on QiTech OS (the app then runs full screen) |
| `QITECH_OS_GIT_TIMESTAMP` | ISO timestamp of the installed commit |
| `QITECH_OS_GIT_COMMIT` | Full commit hash |
| `QITECH_OS_GIT_ABBREVIATION` | Tag, branch or short hash |
| `QITECH_OS_GIT_URL` | Repository URL |

The boot menu label of each generation is `<GIT_ABBREVIATION_ESCAPED>_<GIT_COMMIT>`.
