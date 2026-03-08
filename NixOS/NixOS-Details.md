## Nix Configuration

This document explains the Nix configuration for the QiTech Control, covering how packages are built, how to use the NixOS module, and local development workflows.

### Project Structure

The project uses Nix flakes for reproducible builds and includes configurations for both local development and NixOS system integration:


### Package Descriptions

```bash
## Build the server component
nix build .#server

## Build the electron frontend
nix build .#electron

## Build the default package (server)
nix build
```

### Development Workflow

#### Local Development

For local development without installing system-wide:

```bash
## Enter development shell with all dependencies
nix develop
## OR for non-flake users
nix-shell ./nixos

## Run the server in dev mode
cd server
cargo run

## Run the electron frontend in dev mode
cd electron
npm run dev
```

#### Building Packages

```bash
## Build all packages
nix flake check

## Test build just the server
nix build .#server

## Test build just the electron frontend
nix build .#electron

## Run the built server
./result/bin/qitech-control-server

## Run the built electron app
./result/bin/qitech-control-electron
```

## NixOS System Configuration

This documentation covers the NixOS system configuration for QiTech Control, including system integration, user environment, and system management procedures.

### Configuration Files Overview

The NixOS system is configured through three main files:

- `flake.nix` - The entry point that defines inputs, overlays, and system configuration
- `configuration.nix` - The main NixOS system configuration
- `home.nix` - The Home Manager configuration for the qitech user

After initial setup, it is necessary to add Home Manager to the system using:

```bash
sudo nix-channel --add https://github.com/nix-community/home-manager/archive/master.tar.gz home-manager

sudo nix-channel --update
```

### File Details

```bash
## Update all flake inputs to latest versions
nix flake update

## Update only the qitech-control input
nix flake lock --update-input qitech-control
```

### System Management

#### Updating and Rebuilding the System

To apply changes to your system configuration:

```bash
## Rebuild the system and switch to the new configuration
sudo nixos-rebuild switch --flake .#nixos

## Test a configuration without applying it
sudo nixos-rebuild test --flake .#nixos

## Build but don't activate (creates result symlink)
sudo nixos-rebuild build --flake .#nixos
```

#### Updating QiTech Software

When a new version of QiTech Control is available:

```bash
## Update the QiTech Control flake input
nix flake lock --update-input qitech-control

## Rebuild the system with the updated package
sudo nixos-rebuild switch --flake .#nixos
```

#### Viewing Logs and Troubleshooting

To check the QiTech service logs:

```bash
## View service logs
journalctl -u qitech-control-server

## View logs in real-time
journalctl -u qitech-control-server -f

## Check service status
systemctl status qitech-control-server
```

### Network and Hardware Integration

The QiTech Control software requires specific hardware access:

- **Network Configuration**:
  - The service runs on port 3001 (configured in `configuration.nix`)
  - The firewall is configured to allow access to this port

- **Hardware Access**:
  - Real-time privileges are granted for low-latency operations
  - The `qitech-service` user has permissions for hardware access
  - The `qitech` user belongs to the `realtime` group

### Desktop Integration

The QiTech Electron application is:

- Installed system-wide via the overlay in `flake.nix`
- Set to auto-start via the `home.nix` configuration
- Pinned to the dock for easy access
- Configured with a custom desktop entry and icon

### Environment Variables

The QiTech Control software on NixOS systems includes special environment variables that allow the application to detect it's running in a NixOS environment. These variables can be used in the Electron/React code to enable NixOS-specific features or behaviors.

- **QITECH_OS**: Set to "true" to identify NixOS deployments
- **QITECH_OS_GIT_TIMESTAMP**: Contains an ISO timestamp of the commit the system was built from
- **QITECH_OS_GIT_COMMIT**: Contains the commit hash of the system build
- **QITECH_OS_GIT_ABBREVIATION**: Contains the branch/tag/commit of the system build
- **QITECH_OS_GIT_URL**: Contains the URL of the repository the system was built from

### Common Operations

#### Restarting the QiTech Service

```bash
## Restart the QiTech server
sudo systemctl restart qitech-control-server

## Check if it's running properly
sudo systemctl status qitech-control-server
```

#### Managing the QiTech Application

```bash
## Manually start the QiTech electron app
qitech-control-electron

## Kill any running instances (if needed)
pkill -f qitech-control-electron
```

#### System Rollback

If a configuration causes issues, you can roll back:

```bash
## Boot into previous generation
## Select previous generation from boot menu
## Or roll back without rebooting
sudo nixos-rebuild switch --flake .#nixos --rollback
```
