This page shows where QiTech Control writes its logs and how to read them on a panel and during development.

## Backend logs on a panel

The backend runs as the systemd service `qitech-control-server` and logs to the journal:

```bash
journalctl -u qitech-control-server -f          # follow live
journalctl -u qitech-control-server -b          # everything since the last boot
journalctl -u qitech-control-server --since "1 hour ago"
journalctl -u qitech-control-server -p warning  # warnings and errors only
systemctl status qitech-control-server          # state plus the last lines
```

To hand logs to support without a terminal, use **Setup → Troubleshoot → Export Backend Service Logs**. It saves the output of `journalctl -xb` (the whole journal of the current boot, all services) to a file you choose, for example on a USB drive.

## Log level and format

The service sets two variables in [`nixos/modules/qitech.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/modules/qitech.nix):

| Variable | Value | Effect |
|---|---|---|
| `RUST_LOG` | `info` | See below |
| `RUST_BACKTRACE` | `full` | A panic prints the full backtrace to the journal |

The backend logs with [`tracing`](https://docs.rs/tracing). In the normal server mode, `main.rs` installs `tracing_subscriber::fmt()` with `with_target(false)` and `with_ansi(false)`: plain text lines with timestamp and level, no module path, no colour codes. This subscriber shows `INFO` and above; it doesn't read `RUST_LOG`, so changing the variable doesn't change the level.

A few lines bypass `tracing` and are printed directly to stdout and stderr (bringing network interfaces up, real-time setup warnings). They land in the journal as well.

## Useful messages

| Message | Meaning |
|---|---|
| `no interface found, retrying` (WARN, every 2 s) | No wired interface answers EtherCAT frames. See [Troubleshooting](Troubleshooting#ethercat-shows-no-terminals). |
| ERROR with a transition report | An EtherCAT state change failed; the report lists each terminal's AL status. |
| `EtherCAT lost: Runtime disconnected, please refresh the page to reconnect` (ERROR) | The runtime stopped. Restart the backend. |
| `Failed to set RT priority: …` / `set_irq_affinity failed performance may be degraded` | Missing root or capabilities; the bus runs with more jitter. |
| `laser request failed: …` (WARN) | A Modbus request to the laser failed. |
| `no modbus rtu driver for machine … assigned to port …` (WARN) | A Modbus assignment points to a machine without a Modbus driver. |
| `failed to parse modbus rtu assignments at …` (ERROR) | `modbus_assignments.json` is corrupt; all assignments are ignored. |

## Development

When you run the backend yourself ([Getting started](Getting-Started)), the same log lines go to the terminal.

- `CONTROL_MODE=DEBUG` and `CONTROL_MODE=TUI` don't install the subscriber, so `tracing` output is dropped in those modes. `DEBUG` prints the runtime's session messages to stdout instead; `TUI` shows the runtime in the terminal.
- Log with the `tracing` macros: `tracing::info!`, `tracing::warn!`, `tracing::error!` (and `debug!`/`trace!`, which the default subscriber hides).
- Set `RUST_BACKTRACE=1` (or `full`) to get backtraces on panics.

## Frontend logs

The operator app is an Electron application:

- **Main process** (updates, troubleshooting actions, file export): logs to the terminal it was started from. On a panel, quit the app and start it from a terminal to see them:

  ```bash
  pkill -f qitech-control-electron
  qitech-control-electron
  ```

- **Renderer** (the UI itself): logs to the DevTools console. DevTools are enabled in every build; open them with **Ctrl+Shift+I** (on a panel, with a keyboard attached).

The update screen (**Setup → Update**) shows the full output of the update and system build while it runs.
