# Implementing a New Minimal Machine

A step-by-step walkthrough, using the Wago 750-531 (4-channel digital output) as a running example.

---

## How the pieces fit together

Before touching any code, it helps to understand the three layers you will be working in and what each one does.

1. **Module driver** (`ethercat-hal`) -- speaks the hardware's language. It knows how many bits the module occupies on the EtherCAT bus, how to read input bits into Rust types, and how to write Rust types back out as output bits. One driver file per hardware module.

2. **Machine backend** (`machines`) -- the control logic. It acquires driver handles at startup, exposes a state snapshot to the outside world, and accepts mutations (commands) from the frontend. A tight loop (`act()`) runs once per EtherCAT cycle and keeps everything in sync.

3. **Machine frontend** (`electron`) -- the user interface. It subscribes to the backend's state over a socket.io connection, displays it in the browser, and sends mutations back when the user clicks a button.

Data flows in a circle:

```
Hardware  --->  Module Driver  --->  Machine Backend  --->  Frontend UI
    ^                                                           |
    |                                                           |
    +------ EtherCAT PDO <------ output() <------ mutation <----+
```

Each layer has a **boilerplate template** that you copy and adapt. The templates contain `TODO:` comments at every spot that needs your attention, so you can work through them methodically.

| Layer           | Boilerplate location                                                      |
|-----------------|---------------------------------------------------------------------------|
| Module driver   | `ethercat-hal/src/devices/wago_modules/BOILERPLATE.rs`                    |
| Machine backend | `machines/src/minimal_machines/BOILERPLATE_TEMPLATE/`                     |
| Machine frontend| `electron/src/machines/minimal_machines/BOILERPLATE_TEMPLATE/`            |

---

## Part 1: The module driver

The driver is the lowest layer. It lives in `ethercat-hal/src/devices/wago_modules/` and teaches the framework how to talk to one specific piece of hardware.

### 1.1 Figure out what you are dealing with

Before writing any code, gather a few facts about the hardware module:

- **What kind of I/O is it?** Digital input, digital output, analog input, analog output, or a combination? This determines which "Section" of the boilerplate you will use (A through E).
- **How many channels does it have?** A 4-channel module has four ports; an 8-channel module has eight.
- **What is its product ID?** You can find this in the WAGO ESI file or by reading it from the bus coupler at runtime. It is usually a large decimal number.
- **Which direction does the data flow?** Inputs travel *from* the module *to* the controller (TX PDO). Outputs travel *from* the controller *to* the module (RX PDO). Some modules do both.

For our example, the Wago 750-531 is a **4-channel digital output**. It only receives data (RX), so it has no TX PDO. Its product ID is `2147483714`.

### 1.2 Create the driver file

Open `BOILERPLATE.rs` and read through it. The file is split into two halves: the top half contains five commented-out "Sections" (A through E), each tailored to a different device type. The bottom half is the shared skeleton that every driver needs.

1. **Copy** `BOILERPLATE.rs` to a new file named after your module, e.g. `wago_750_531.rs`.
2. **Find and replace** the placeholders throughout the file:
   - `Wago750_XXX` becomes `Wago750_531`
   - `WAGO_750_XXX` becomes `WAGO_750_531`
   - `750_XXX` becomes `750_531`
3. **Uncomment the section** that matches your device type. For a digital output module, that is Section B. Delete all the other sections -- they are just there as examples.
4. **Adjust the port count.** The template defaults to 4 ports. If your module has a different number (say 8), add or remove enum variants and PDO fields accordingly.
5. **Set the product ID** at the bottom of the file, replacing the `todo!()` with the actual number.
6. **Wire up the `EthercatDevice` methods** in the skeleton at the bottom. The section you uncommented includes commented-out code snippets labeled "Paste into `input()`" and "Paste into `output()`". Follow those instructions to fill in the `input()`, `output()`, `input_len()`, and `output_len()` methods. For a pure output device, `input()` just returns `Ok(())` and `input_len()` returns `0`.
7. **Add the PDO struct** as a field on the main device struct, and initialize it with `::default()` in the `new()` constructor.

The driver boilerplate README inside the file itself walks through each of these steps in more detail, but the basic idea is: uncomment one section, delete the rest, adjust for your channel count, and fill in the blanks.

### 1.3 Register the driver

After creating the file, three small registrations make the rest of the system aware of it:

1. **`wago_modules/mod.rs`** -- add `pub mod wago_750_531;` so the module is compiled.
2. **`wago_750_354.rs` (the bus coupler)** -- this file needs to know about your module in two places:
   - **`get_modules()`**: add a match arm for your product ID that sets `has_tx` / `has_rx` and a human-readable name.
   - **`init_slot_modules()`**: add a match arm that constructs your device with `Arc::new(RwLock::new(Wago750_531::new()))`.
3. **Import your constants** at the top of `wago_750_354.rs` so the match arms can reference them.

At this point you should be able to run `cargo check -p ethercat-hal` and see the driver compile without errors.

---

## Part 2: The machine backend

The machine backend wraps one or more driver handles into a "machine" -- a self-contained unit with state, an API, and an update loop. It lives in `machines/src/minimal_machines/`.

### 2.1 Pick a machine ID

Every machine type in the system has a unique `u16` identifier. Open `machines/src/lib.rs`, look at the existing constants, and add yours with the next available hex value:

```rust
pub const WAGO_750_531_MACHINE: u16 = 0x0047;
```

This number ties the backend, frontend, and device configuration together. It does not need to relate to the hardware model number -- it is just a unique key.

### 2.2 Create the machine directory

Copy the backend `BOILERPLATE_TEMPLATE/` directory into `minimal_machines/` and rename it (e.g. `wago_750_531_machine/`). Then do a find-and-replace across all four files:

| Find             | Replace with               |
|------------------|----------------------------|
| `MyMachine`      | `Wago750_531Machine`       |
| `MY_MACHINE_ID`  | `WAGO_750_531_MACHINE`     |

The directory contains four files, each with a specific job:

#### `mod.rs` -- the struct and its helpers

This file defines the machine struct. The first several fields are mandatory plumbing (message channels, identification, namespace handle, timing). After those, you add your own fields -- typically hardware handles and any local state the UI needs to see.

For a 4-channel digital output machine, that means an array of four `DigitalOutput` handles (to control the hardware) and a `[bool; 4]` array to track the current state.

You also write small helper methods here. `get_state()` builds a snapshot of the current state. `emit_state()` broadcasts it to any connected frontend. Domain methods like `set_output()` or `set_all_outputs()` modify the local state, push it to the hardware, and emit the update.

#### `new.rs` -- startup and hardware acquisition

This is where the machine grabs its hardware handles at startup. The boilerplate shows two patterns:

- **Pattern A** is for Beckhoff-style EtherCAT terminals, where each device sits directly on the bus.
- **Pattern B** is for WAGO couplers, where a bus coupler (the 750-354) has expansion modules plugged into its local backplane.

For our 750-531 example we use Pattern B. The constructor:
1. Calls `get_ethercat_device` to find the WAGO 750-354 coupler.
2. Calls `initialize_modules` to discover what modules are plugged in.
3. Calls `init_slot_modules` to set up the PDO offset mapping.
4. Downcasts slot 0 to our `Wago750_531` type.
5. Creates `DigitalOutput::new()` handles for each port.
6. Builds the machine struct with all those handles.

#### `api.rs` -- events and mutations

This file defines the contract between backend and frontend:

- **`StateEvent`** is a serializable struct containing every field the UI needs. For us, that is `outputs_on: [bool; 4]`.
- **`Mutation`** is a tagged enum of every action the UI can trigger. For us, that is `SetOutput { index, on }` and `SetAllOutputs { on }`.
- **`api_mutate()`** deserializes incoming JSON into a `Mutation` and dispatches it to the appropriate helper method.

The names you choose here -- `"SetOutput"`, `"SetAllOutputs"` -- will appear as string tags in the JSON the frontend sends. They must match exactly on both sides.

#### `act.rs` -- the update loop

`act()` is called once per EtherCAT cycle (typically 1 kHz). It does two things:
1. Drains the inbound message queue (API calls from the frontend).
2. Every ~33 ms, broadcasts the current state to any subscribed frontends.

For simple output-only machines, this file usually needs no changes beyond the rename. Input machines might read hardware values here before emitting state.

### 2.3 Register the machine

Four registration points make the system aware of your new machine:

1. **`minimal_machines/mod.rs`** -- add `pub mod wago_750_531_machine;`
2. **`machines/src/registry.rs`** -- import your machine struct and register it:
   ```rust
   use crate::minimal_machines::wago_750_531_machine::Wago750_531Machine;
   mc.register::<Wago750_531Machine>(Wago750_531Machine::MACHINE_IDENTIFICATION);
   ```
3. **`machines/src/machine_identification.rs`** -- import your constant and add a match arm in the `slug()` method. **This step is easy to forget**, and missing it causes a runtime panic ("Unknown machine id") rather than a compile error:
   ```rust
   use crate::WAGO_750_531_MACHINE;
   // inside slug():
   x if x == WAGO_750_531_MACHINE => "wago_750_531_machine".to_string(),
   ```
4. **`machines/src/lib.rs`** -- you already added the constant here in step 2.1.

Run `cargo check -p machines` to verify everything compiles.

---

## Part 3: The machine frontend

The frontend is a React/TypeScript application that lives in `electron/src/machines/minimal_machines/`. It connects to the backend over socket.io, displays the machine's state, and sends mutations when the user interacts with the UI.

### 3.1 Create the frontend directory

Copy the frontend `BOILERPLATE_TEMPLATE/` directory and rename it (e.g. `wago750531machine/`). Note that frontend directories use lowercase without underscores, unlike the snake_case backend directories.

Do a find-and-replace across all four files:

| Find                   | Replace with                    |
|------------------------|---------------------------------|
| `MyMachine`            | `Wago750_531Machine`            |
| `myMachine`            | `wago750_531Machine`            |
| `myMachineSerialRoute` | `wago750_531MachineSerialRoute` |
| `mymachine`            | `wago750531machine`             |

The directory contains four files:

#### `Wago750_531MachineNamespace.ts` -- real-time state subscription

This file is the bridge between the backend's socket.io events and the frontend's React state. It contains:

- A **Zod schema** that mirrors the Rust `StateEvent` struct. The field names and types must match exactly -- for us, `outputs_on: z.array(z.boolean()).length(4)`.
- A **Zustand store** that holds the parsed state.
- A **message handler** that parses incoming events and updates the store.
- A **hook** (`useWago750_531MachineNamespace`) that components call to subscribe.

The boilerplate handles all the wiring. You only need to define the schema and possibly add extra event types if your machine emits more than just `StateEvent`.

#### `useWago750_531Machine.ts` -- the main React hook

This hook is the primary interface that page components use. It:

1. Reads the machine serial number from the URL.
2. Builds a `MachineIdentificationUnique` from the serial and the machine's properties.
3. Subscribes to the backend state via the namespace hook.
4. Wraps the state in an optimistic layer so the UI updates instantly when the user clicks a button, without waiting for the server round-trip.
5. Defines mutation functions (`setOutput`, `setAllOutputs`) that apply optimistic updates *and* send the real mutation to the backend.

Each mutation function follows the same pattern: call `updateStateOptimistically` with an immer producer (to update the local state instantly) and a callback (to send the actual request to the backend). The `action` string in the request must match the Rust `Mutation` variant name exactly.

#### `Wago750_531MachinePage.tsx` -- the top-bar

A thin wrapper that renders the navigation tabs at the top of the page. For simple machines with just a "Control" tab, the boilerplate works almost as-is -- you only need to update the pathname and route reference.

#### `Wago750_531MachineControlPage.tsx` -- the actual UI

This is where you build the user-facing controls. The boilerplate provides layout components:

- `<Page>` wraps the entire content area.
- `<ControlGrid columns={2}>` arranges cards in a responsive grid.
- `<ControlCard title="...">` groups related controls.
- `<SelectionGroup>`, `<Slider>`, `<Toggle>`, `<NumericInput>`, etc. are pre-built control widgets.

For the 750-531, the control page has two cards: one with a 2x2 grid of individual On/Off toggles (one per output channel), and one with a master "Turn All On / Turn All Off" control.

Always define a `safeState` with sensible defaults so the page renders cleanly before the first real state arrives from the backend.

### 3.2 Register the frontend

Three registration points:

1. **`electron/src/machines/properties.ts`** -- add a `MachineProperties` object with the machine name, slug (must match the directory name), icon, machine identification (vendor + machine ID, matching the Rust constants), and device roles. Then add it to the `machineProperties` array.

2. **`electron/src/routes/routes.tsx`** -- import your two page components at the top, create a serial route and a control sub-route, and wire them into the route tree's `addChildren` call.

3. **Verify the build** with `npx tsc --noEmit` to catch any type errors.

---

## Checklist summary

Here is the full sequence of touches across the codebase, in order:

### Driver (ethercat-hal)
- [ ] Create `wago_modules/wago_750_531.rs` from `BOILERPLATE.rs`
- [ ] Register in `wago_modules/mod.rs`
- [ ] Register in `wago_750_354.rs` (`get_modules` + `init_slot_modules` + imports)

### Backend (machines)
- [ ] Add machine ID constant in `lib.rs`
- [ ] Create `minimal_machines/wago_750_531_machine/` from `BOILERPLATE_TEMPLATE/`
- [ ] Fill in `mod.rs`, `new.rs`, `api.rs`, `act.rs`
- [ ] Register in `minimal_machines/mod.rs`
- [ ] Register in `registry.rs`
- [ ] Add slug in `machine_identification.rs` (easy to forget -- causes a runtime panic!)
- [ ] `cargo check -p machines`

### Frontend (electron)
- [ ] Create `minimal_machines/wago750531machine/` from `BOILERPLATE_TEMPLATE/`
- [ ] Fill in namespace, hook, page, and control page
- [ ] Add machine properties in `properties.ts`
- [ ] Add routes in `routes.tsx`
- [ ] `npx tsc --noEmit`

---

## Common pitfalls

- **Forgetting `machine_identification.rs`**: this is the only registration that causes a *runtime* panic instead of a compile error. Always add your machine slug there.
- **Mismatched mutation names**: the `action` string in the frontend JSON (`"SetOutput"`) must exactly match the Rust `Mutation` enum variant (`SetOutput`). A typo will silently fail to deserialize.
- **Mismatched state field names**: the Zod schema field names (`outputs_on`) must exactly match the Rust `StateEvent` field names. Serde serializes Rust struct fields as-is by default.
- **Wrong PDO direction**: if you set `has_tx` / `has_rx` incorrectly in `wago_750_354.rs`, the coupler will calculate wrong PDO offsets and your bits will land in the wrong place.
- **Forgetting to drop the coupler guard**: in `new.rs`, after extracting the slot device from the coupler, you must `drop(coupler)` before the function returns, or the write lock will deadlock the system.
