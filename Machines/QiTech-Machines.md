This page lists every QiTech machine, the software that runs it, its machine ID and where its documentation lives.

## Machine overview

The operator UI shows the product names below. The backend uses its own software type names, so a product and its software type often carry different version numbers (the Winder V2 runs `winder_v1`, the Extruder V3 runs `extruder_v2`). All machines use vendor ID 1 (QiTech).

| Product | Software type / schema | Vendor / machine ID | Frontend slug | Supported | Page / manual | Video |
|---|---|---|---|---|---|---|
| **Winder V2**<br>Filament winder | `WinderV1_Regular`<br>`winder_v1.yaml` | 1 / 2 | `winder2` | Yes | [Winder](Winder) · [Manual](Winder-Manual) | [Video](https://youtu.be/f2kzh6kpQWE?si=HEYcLOaC9gWSp2Wo) |
| **XL Winder V1**<br>Large-scale winder | Winder V2 software with XL mode | 1 / 2 | `winder2` | Yes | [Winder](Winder) · [Manual](Winder-Manual) | [Video](https://youtu.be/ynI6ioWIQQY?si=4EDVKXbgIqrvGGtY) |
| **Winder V2 (EL7031-0030 spool)**<br>Winder with EL7031-0030 spool drive | `WinderV1_7031_Spool`<br>`winder_v1_7031_0030_spool.yaml` | 1 / 98 | `winder2_7031` | Yes | [Winder](Winder) · [Manual](Winder-Manual) | – |
| **Extruder V2**<br>Single-screw extruder | `ExtruderV1`<br>`extruder_v1.yaml` | 1 / 4 | `extruder2` | Yes | [Extruder](Extruder) · [Manual](Extruder-Manual) · [Inverter](Mitsubishi-Inverter) | [Video](https://youtu.be/gchoG-yGczI?si=bEM4daf5eOVaU5_2) |
| **Extruder V3**<br>Single-screw extruder | `ExtruderV2`<br>`extruder_v2.yaml` | 1 / 22 | `extruder3` | Yes | [Extruder](Extruder) · [Manual](Extruder-Manual) · [Inverter](Mitsubishi-Inverter) | [Video](https://youtu.be/ipHHuPzCvn4?si=iey24wbox8853kPh) |
| **Aquapath V1**<br>Filament water cooling | `AquapathV1`<br>`aquapath_v1.yaml` | 1 / 9 | `aquapath1` | Yes | [Aquapath](Aquapath) · [Manual](Aquapath-Manual) | [Video](https://youtu.be/_T5z1J8bl_k?si=uOC1hIQ1EAP0cHIF) |
| **Laser V1**<br>Diameter measuring laser | `LaserV1`<br>`laser_v1.yaml` | 1 / 6 | `laser1` | Yes | [Laser](Laser) · [Manual](Laser-Manual) | [Video](https://youtu.be/WDM34lj4afM?si=MZzUKkHCrzH4P0aA) |
| **Rewinder V1**<br>Rewinds spools | – | 1 / 3 | `rewinder` | Not yet | – | – |
| **Buffer V1**<br>Filament buffering system | – | 1 / 8 | `buffer1` | Not yet | – | [Video](https://youtu.be/VR5mEdZDPA0?si=eip7dQXU4zaXK7Ev) |
| **WAGO Power V1**<br>WAGO power distribution | – | 1 / 10 | `wago_power1` | Not yet | – | – |
| **Gluetex**<br>Special winder | – | 1 / 11 | – | Not yet | – | [Video](https://youtu.be/xyaHwxXguw4?t=32) |
| **Pelletizer V1**<br>Filament chopper | – | 1 / 15 | – | Not yet | – | [Video](https://youtu.be/O8YuS5hTkvQ?si=jSsUonc55LB66rOE) |
| **Dryer V1**<br>Polymer dryer | `DryerV1`<br>`dryer_v1.yaml` | 1 / 16 | `dryerV1` | On branch | [Dryer](Dryer) | [Video](https://youtu.be/6hdmUUAdZp0?si=eKOW1WlgkqTpnfdS) |
| **Mixer V1**<br>Dual-hopper masterbatch mixer | `MixerV1`<br>`mixer_v1.yaml` | 1 / 18 | `mixerV1` | On branch | [Mixer](Mixer) | – |

- **Supported**: *Yes* means the backend registers the machine type in [`qitech_control/src/main.rs`](https://github.com/qitechgmbh/control/blob/master/qitech_control/src/main.rs) with its schema in [`qitech_control/schemas/`](https://github.com/qitechgmbh/control/tree/master/qitech_control/schemas). *Not yet* means there is no backend for it; a frontend slug means the UI still has its pages. *On branch* means it's implemented but not yet merged into `master` — Dryer V1 on `dryer-v2-pr`, Mixer V1 on `mixer-v2-pr`.
- **XL Winder V1** is a Winder V2 with XL mode switched on in the winder settings, which raises the traverse limit to 385 mm.
- **Laser V1** is a Modbus RTU device: assign its serial port once on Setup → Modbus.
- The **Winder V2 (EL7031-0030 spool)** variant drives the spool motor through an EL7031-0030 stepper terminal instead of the EL7041-0052 of the regular Winder V2.

## Legacy products

These machines are not controlled by QiTech Control.

| Product | Description | Video |
|---|---|---|
| Winder V1 | Filament winder, replaced by Winder V2 | [Video](https://youtu.be/4aE4cFhioKA?si=Xdj_LVnFrAYWnLm6) |
| Mini Schredder V1 | Small plastic crusher | [Video](https://youtu.be/m8NplNqdu2Q?si=x6zjDktJtpbSMSmu) |
| Pro Schredder V1 | Large plastic crusher | [Video](https://youtu.be/pSaVMqp06pU?si=y61enutRpxKscBm4) |

## Machine IDs

Every machine type has a vendor ID and a machine ID. The backend reads them from the schema's `identification` block, EtherCAT machines store them in the terminal EEPROM when they are assigned (see [Identification](Identification)), and the frontend registry [`electron/src/machines/properties.ts`](https://github.com/qitechgmbh/control/blob/master/electron/src/machines/properties.ts) uses them to pick the UI.

## Reserved machine IDs

Never reuse a machine ID, even after a machine is dropped: panels and saved presets still refer to it. The frontend registry assigns the IDs below, including test and example machines. ID 15 belongs to a machine from the overview that has no registry entry. Pick a new ID that appears nowhere in this table.

| ID | Hex | Registry name | Slug | Kind |
|---|---|---|---|---|
| 2 | `0x0002` | Winder V2 | `winder2` | Product |
| 3 | `0x0003` | Rewinder V1 | `rewinder` | Product |
| 4 | `0x0004` | Extruder V2 | `extruder2` | Product |
| 6 | `0x0006` | Laser V1 | `laser1` | Product |
| 7 | `0x0007` | Mock V1 | `mock1` | Test |
| 8 | `0x0008` | Buffer V1 | `buffer1` | Product |
| 9 | `0x0009` | Aquapath V1 | `aquapath1` | Product |
| 10 | `0x000A` | WAGO Power V1 | `wago_power1` | Product |
| 11 | `0x000B` | Gluetex | – | Product (no registry entry) |
| 14 | `0x000E` | Wago DO Test V1 | `wagodotestmachine` | Test |
| 15 | `0x000F` | Pelletizer V1 | – | Product (no registry entry) |
| 16 | `0x0010` | Dryer V1 | `dryerV1` | Product (registry entry on `dryer-v2-pr`) |
| 17 | `0x0011` | TestMotor V1 | `testmotor` | Test |
| 18 | `0x0012` | Mixer V1 | `mixerV1` | Product (registry entry on `mixer-v2-pr`) |
| 22 | `0x0016` | Extruder V3 | `extruder3` | Product |
| 51 | `0x0033` | TestMachine V1 | `testmachine` | Test |
| 52 | `0x0034` | IP20 Test V1 | `ip20testmachine` | Test |
| 53 | `0x0035` | AnalogTest V1 | `analogInputTestMachine` | Test |
| 54 | `0x0036` | Wago AI Test V1 | `wagoaitestmachine` | Test |
| 55 | `0x0037` | TestMachineStepper V1 | `testmachinestepper` | Test |
| 57 | `0x0039` | Bottlecaps Example V1 | `bottlecapstest` | Example |
| 64 | `0x0040` | Digital Input Machine V1 | `digitalInputTestMachine` | Test |
| 65 | `0x0041` | WAGO 8ch DIO Test V1 | `wago8chdiotestmachine` | Test |
| 66 | `0x0042` | Wago 750-501 DO Test V1 | `wago750501testmachine` | Test |
| 67 | `0x0043` | WAGO 750-430 8CH DI V1 | `wago750430dimachine` | Test |
| 68 | `0x0044` | WAGO 750-460 4CH RTD V1 | `wago750460machine` | Test |
| 70 | `0x0046` | Wago 750-553 AO V1 | `wago750553machine` | Test |
| 71 | `0x0047` | Wago 750-531 4CH DO V1 | `wago750531machine` | Test |
| 98 | `0x0062` | Winder V2 (EL7031-0030 spool) | `winder2_7031` | Product |
| 103 | `0x0067` | WagoSerial V1 | `wago_serial` | Test |

## Adding a new machine

Pick an unused ID from the table above, then follow [Adding-A-Machine](Adding-A-Machine). The system design behind machines is described in [Architecture](Architecture).
