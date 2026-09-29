The operator UI is an Electron app with a React renderer in [`electron/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron): every connected machine gets its own pages with live values, graphs, settings and presets.

<img width="500" alt="Tablet showing the Winder V2 control page" src="assets/frontend-winder-tablet.png" />

## Stack

| Concern | Library |
|---|---|
| Shell | [Electron](https://www.electronjs.org/), built with [Vite](https://vite.dev/) and `vite-plugin-electron` |
| UI | React, [Tailwind](https://tailwindcss.com/), [Radix](https://www.radix-ui.com/) primitives in `components/ui/` |
| Routing | [TanStack Router](https://tanstack.com/router) (code-based routes, memory history) |
| State | [Zustand](https://zustand-demo.pmnd.rs/) stores, [immer](https://immerjs.github.io/immer/) for updates |
| Validation | [Zod](https://zod.dev/) for everything received from or sent to the backend |
| Live data | `socket.io-client` with `socket.io-msgpack-parser` |
| Graphs | [uPlot](https://github.com/leeoniya/uPlot) in `components/graph/` |
| Translations | i18next in `localization/` |

## Source layout

All paths are relative to [`electron/src/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron/src).

| Path | Contents |
|---|---|
| `main.ts` | Electron main process: single-instance lock, creates the window, registers the IPC listeners, loads the Vite dev server URL or the built `index.html`. |
| `preload.ts` | Calls `exposeContexts()` (`helpers/ipc/context-exposer.ts`), which exposes the IPC APIs to the renderer through `contextBridge`. |
| `renderer.ts`, `App.tsx` | Renderer entry: theme, language, toasts and the `RouterProvider`. |
| `routes/routes.tsx` | The whole route tree. `routes/router.tsx` creates the router, starting at `/_sidebar/setup/ethercat`. |
| `client/` | Backend connection: `socketioStore.ts`, `mainNamespace.ts`, `useClient.tsx`, `useMachines.tsx`. |
| `machines/<family>/<slug>/` | One module per machine UI, for example `machines/laser/laser1/`. |
| `machines/properties.ts` | Machine registry: every machine the UI knows. |
| `machines/types.ts` | `MachineProperties` and the Zod schemas for machine identification. |
| `setup/` | Setup pages: EtherCAT, Modbus, Machines, Update, Troubleshoot. |
| `components/` | Shared UI: `Page`, `SidebarLayout`, `Topbar`, `Table`, `Toast`, `graph/`, `preset/`, `ui/`. |
| `control/` | Control widgets: `ControlCard`, `ControlGrid`, `EditValue`, `TimeSeriesValue`, `units.tsx`. |
| `lib/` | Helpers: `timeseries.ts`, `useStateOptimistic.tsx`, `preset/` and more. |
| `stores/` | App-wide Zustand stores: graph settings, markers, logs, update progress, GitHub source. |
| `helpers/ipc/<feature>/` | Renderer ↔ main process IPC, one folder per feature (see below). |
| `tests/unit/`, `tests/e2e/` | Vitest and Playwright tests. |

## Talking to the backend

The UI connects to the backend on `http://localhost:3001`. Live data arrives over Socket.IO, commands go out over REST. The wire formats are documented on [API](API).

### Live data (Socket.IO)

- `useSocketioStore` (`client/socketioStore.ts`) opens one Socket.IO connection per namespace and decodes MessagePack.
- Namespaces are `/main` and `/machine/{vendor}/{machine}/{serial}`, the same per-machine namespace the backend emits into.
- Every event has the shape `{ name, data, ts }`. `eventSchema(dataSchema)` builds the Zod schema; handlers parse each event and dispatch on `name`.
- `ThrottledStoreUpdater` collects updates in a buffer and writes them to the Zustand store every 33 ms (about 30 FPS), so high-rate live values don't flood React with re-renders.
- `mainNamespace.ts` handles `MachinesEvent`, `EthercatDevicesEvent`, `EthercatStateEvent`, `EthercatInterfaceDiscoveryEvent` and `ModbusDevicesEvent`. `useMachines()` turns `MachinesEvent` into the machine list: only machines without an error that exist in the registry.

### Commands (REST)

`client/useClient.tsx` wraps the REST calls. Machine commands go to `POST /api/v1/machine/mutate` with this body:

```json
{
  "machine_identification_unique": {
    "machine_identification": { "vendor": 1, "machine": 6 },
    "serial": 42
  },
  "data": { "SetTargetDiameter": 1.75 }
}
```

`useMachineMutate(schema)` validates the body with Zod before sending it and parses the `{ success, error }` response; failures show a toast. The same client also calls `/api/v1/write_machine_device_identification`, `/api/v1/write_modbus_device_assignment` and `/api/v1/modbus/scan` for the setup pages. See [API](API#rest-api) and [API](API#socketio).

## Machine modules

A machine UI lives in `machines/<family>/<slug>/`. Laser V1 (`machines/laser/laser1/`) is a compact example:

| File | Role |
|---|---|
| `laser1Namespace.ts` | Zod schemas for `StateEvent` and `LiveValuesEvent`, the namespace store (`state`, `defaultState`, time series), the message handler, and `useLaser1Namespace()`. |
| `useLaser1.ts` | Machine hook: reads the namespace, keeps an optimistic copy of the state (`useStateOptimistic` with immer), and exposes setters such as `setTargetDiameter()` that call `useMachineMutate`. |
| `Laser1Page.tsx` | `Topbar` with the tabs Control, Graphs, Config, Manual, Presets. |
| `Laser1ControlPage.tsx`, `Laser1Graph.tsx`, `Laser1SettingsPage.tsx`, `Laser1Manual.tsx`, `Laser1PresetsPage.tsx` | One component per tab. |

`routes/routes.tsx` mounts each machine at `/_sidebar/machines/<slug>/$serial` with one child route per tab (`control`, `graphs`, `settings`, `manual`, `presets`).

A state event with `is_default_state: true` is also stored as `defaultState`; settings and presets use it as the machine defaults.

## Machine registry

`machines/properties.ts` holds one `MachineProperties` entry per machine and the list `machineProperties`:

| Field | Meaning |
|---|---|
| `name`, `version` | Shown together in the UI, for example "Winder" + "V2". |
| `slug` | Route segment, for example `winder2`. |
| `icon` | Sidebar icon. |
| `machine_identification` | `vendor` (QiTech = `0x0001`) and `machine` (the machine ID). |
| `device_roles` | EtherCAT roles and the terminals allowed for each, used by Setup → Machines. |
| `modbus_rtu` | `true` if the machine is driven by a Modbus RTU device and selectable on Setup → Modbus. |

The registry lists more machines than the backend runs. The backend registers six machine types (Winder V2, Winder V2 with EL7031-0030 spool, Extruder V2, Extruder V3, Aquapath V1, Laser V1); the other entries have UI modules but never appear because no backend reports them. [QiTech-Machines](QiTech-Machines) maps UI names to backend types, and [QiTech-Machines](QiTech-Machines#reserved-machine-ids) lists every machine ID in use.

## Setup pages

| Page | Files | Purpose |
|---|---|---|
| EtherCAT | `EthercatPage.tsx`, `DeviceEepromDialog.tsx` | Lists the EtherCAT devices with their assigned machine, serial and role, and writes a new assignment to the device. |
| Modbus | `ModbusPage.tsx`, `ModbusAssignDialog.tsx` | Scans serial ports and assigns Modbus RTU devices (for example the laser) to a machine. |
| Machines | `MachinesPage.tsx` | Lists the machines the backend reports, with vendor, serial and error. |
| Update | `ChooseVersionPage.tsx`, `ChangelogPage.tsx`, `UpdateExecutePage.tsx`, `GithubSourceDialog.tsx` | Picks a tag, branch or commit, shows its changelog and runs the update. |
| Troubleshoot | `Troubleshoot.tsx` | Reboots the panel, restarts the backend, exports logs. |

## IPC with the main process

Each feature in `helpers/ipc/<feature>/` has three files: `<feature>-channels.ts` (channel names), `<feature>-context.ts` (exposed to the renderer in `preload.ts`) and `<feature>-listeners.ts` (`ipcMain` handlers, registered in `listeners-register.ts`).

| Feature | Channels (prefix) | Used for |
|---|---|---|
| `window` | `window:` | Minimize, maximize, full screen, close. |
| `theme` | `theme-mode:` | Light, dark and system theme. |
| `environment` | `environment:` | Reads `QITECH_OS` and the OS git info set by the NixOS image. |
| `update` | `update:` | Fetches tags and branches, runs the update, stores the GitHub token. |
| `troubleshoot` | `troubleshoot:` | Reboot, backend restart, log export. |
| `nixos` | `nixos:` | Lists, switches and deletes NixOS generations. |
| `export` | `export:` | Saves files and ejects USB drives. |

## Presets

`components/preset/` and `lib/preset/` let operators save and reload machine settings. How to add presets to a machine UI: [Presets](Presets).

## GPU and memory

- On the panel, the launcher `qitech-control-electron` from [`nixos/packages/electron.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/packages/electron.nix) starts Electron with `--enable-gpu --ignore-gpu-blocklist --enable-gpu-rasterization`, so Chromium renders on the GPU instead of falling back to software rendering, which makes graphs stutter. It also runs Electron with `nice -n -20`, `--no-sandbox` and `--single-instance`.
- `hardware.graphics.enable = true` in [`nixos/os/configuration.nix`](https://github.com/qitechgmbh/control/blob/jse-control-v2/nixos/os/configuration.nix) provides the GPU drivers.
- `main.ts` raises the renderer's V8 heap limit to 4 GB (`--max-old-space-size=4096`); `npm start` gives Node the same limit.
- The GPU flags live in the Nix wrapper, not in `main.ts`: `npm start` on a development machine runs with Electron's defaults.
- The NixOS image sets `QITECH_OS=true`, which opens the window in full screen.

More on panel performance: [Performance-Stability](Performance-Stability).

## Build and test

Run these in `electron/`:

| Command | What it does |
|---|---|
| `npm start` | Vite dev server with Electron and hot reload. |
| `npm run build` | `vite build`: renderer to `dist/`, main process and preload to `dist-electron/`. |
| `npm test` | Vitest unit tests in `src/tests/unit/` (jsdom). `npm run test:watch` keeps them running. |
| `npm run test:e2e` | Playwright tests in `src/tests/e2e/`. `npm run test:all` runs both suites. |
| `npm run lint` / `npm run lint:write` | ESLint check / fix. |
| `npm run format` / `npm run format:write` | Prettier check / write. |
| `npm run sbom` | Writes a CycloneDX SBOM (spec 1.6) to `electron/sbom.json`. |

CI runs `tsc`, build, tests, format, lint and SBOM on every pull request; see [Contributing](Contributing). Formatting and lint rules: [Code-Style](Code-Style).

## Adding a machine UI

Copy [`machines/minimal_machines/BOILERPLATE_TEMPLATE/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron/src/machines/minimal_machines/BOILERPLATE_TEMPLATE), mirror the backend's events as Zod schemas in the namespace file, register the machine in `machines/properties.ts` and add its routes to `routes/routes.tsx`. The step-by-step guide is [Adding-A-Machine](Adding-A-Machine).
