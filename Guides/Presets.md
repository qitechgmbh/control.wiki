Presets let an operator save a machine's settings under a name, apply them later and move them between panels as JSON files; this page shows how to add presets to a machine UI.

## How presets work

| Topic | Behaviour |
|---|---|
| Storage | In the Electron renderer's `localStorage` under the key `preset-storage`, through a Zustand `persist` store (`lib/preset/presetStore.ts`). The backend doesn't store presets, so they stay on the panel they were made on. |
| Scope | Per machine type (vendor + machine ID), not per serial number. Every Laser V1 connected to the panel sees the same presets. |
| Format | `{ id, name, lastModified, machineIdentification, schemaVersion, data }`, defined by `presetSchema()` in `lib/preset/preset.ts`. `data` holds the machine-specific values. |
| Latest Machine Settings | Created automatically the first time the presets page opens for a machine type, and refreshed with the current state while that page is open. Read-only, can't be exported. |
| Machine Defaults | Built from the backend's default state. Read-only. |
| Operator actions | Save the current settings as a new preset, apply, overwrite with the current settings, delete, export to `<name>.preset.json`, import from a file. Import rejects presets of another machine type. |
| Active marker | A preset is marked active when its data equals the current state. |

The code is split into the UI in [`electron/src/components/preset/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron/src/components/preset) (`PresetsPage`, cards, dialogs, preview table) and the logic in [`electron/src/lib/preset/`](https://github.com/qitechgmbh/control/tree/jse-control-v2/electron/src/lib/preset) (`preset.ts`, `presetStore.ts`, `usePresets.ts`).

## Add presets to a machine UI

A machine gets presets through one page component that renders `PresetsPage`. The steps below follow [`Laser1PresetsPage.tsx`](https://github.com/qitechgmbh/control/blob/jse-control-v2/electron/src/machines/laser/laser1/Laser1PresetsPage.tsx); the winder and extruder pages work the same way.

### 1. Define the preset data

Describe the values a preset stores as a Zod schema and register it under schema version `1`:

```tsx
const laser1PresetDataSchema = z
  .object({
    targetDiameter: z.number(),
    lowerTolerance: z.number(),
    higherTolerance: z.number(),
  })
  .partial();

type Laser1 = z.infer<typeof laser1PresetDataSchema>;

const schemas = new Map([[1, laser1PresetDataSchema]]);
```

`.partial()` lets a preset load even if a field is missing. The map key is the schema version the preset was saved with.

### 2. Describe the preview

The preview table on each preset card lists one row per entry:

```tsx
const previewEntries: PresetPreviewEntries<Laser1> = [
  {
    name: "Target Diameter",
    unit: "mm",
    renderValue: (data: Laser1) => data?.targetDiameter?.toFixed(3),
  },
  {
    name: "Lower Tolerance",
    unit: "mm",
    renderValue: (data: Laser1) => data?.lowerTolerance?.toFixed(3),
  },
  {
    name: "Higher Tolerance",
    unit: "mm",
    renderValue: (data: Laser1) => data?.higherTolerance?.toFixed(3),
  },
];
```

`renderValue` returns a string; returning `undefined` shows "N/A". `unit` is a `Unit` from `electron/src/control/units.tsx`. To add a gap between groups of rows, put `previewSeparator` (exported by `PresetPreviewTable.tsx`) into the list.

### 3. Convert between machine state and preset data

Inside the page component, write two functions with the machine hook:

```tsx
export function Laser1PresetsPage() {
  const {
    setTargetDiameter,
    setLowerTolerance,
    setHigherTolerance,
    defaultState,
    state,
  } = useLaser1();

  // preset -> machine: send each value, fall back to a default if the preset lacks it
  const applyPreset = (preset: Preset<Laser1>) => {
    setTargetDiameter(preset?.data?.targetDiameter ?? 1.75);
    setLowerTolerance(preset?.data?.lowerTolerance ?? 0.05);
    setHigherTolerance(preset?.data?.higherTolerance ?? 0.05);
  };

  // machine state -> preset data
  const toPresetData = (s: typeof state): Laser1 => ({
    targetDiameter: s?.laser_state.target_diameter,
    lowerTolerance: s?.laser_state.lower_tolerance,
    higherTolerance: s?.laser_state.higher_tolerance,
  });

  // ...
}
```

`applyPreset` calls the same setters the control page uses, so each value becomes a normal `POST /api/v1/machine/mutate` request.

### 4. Render the presets page

```tsx
  return (
    <PresetsPage
      machine_identification={laser1.machine_identification}
      currentState={toPresetData(state)}
      schemas={schemas}
      schemaVersion={1}
      applyPreset={applyPreset}
      previewEntries={previewEntries}
      defaultState={toPresetData(defaultState)}
    />
  );
```

| Prop | Meaning |
|---|---|
| `machine_identification` | From the machine's entry in `machines/properties.ts`. Presets are stored and filtered by it. |
| `currentState` | Current machine state as preset data. Used for new presets, overwrites, the Latest Machine Settings card and the active marker. |
| `schemas`, `schemaVersion` | All supported schema versions and the version new presets are saved with. |
| `applyPreset` | Called when the operator applies a preset. |
| `previewEntries` | Rows of the preview table. |
| `defaultState` | Optional. Shown as the Machine Defaults card. |

### 5. Add the route and the tab

- In `electron/src/routes/routes.tsx`, add a child route with `path: "presets"` under the machine's `<slug>/$serial` route (see `laser1PresetsRoute`) and list it in the route tree.
- In the machine's page component (for example `Laser1Page.tsx`), add the tab: `{ link: "presets", activeLink: "presets", title: "Presets", icon: "lu:Save" }`.

## Change the preset format

Saved presets outlive code changes, so a new format needs a migration. When a preset loads, `usePresets` parses its `data` with the schema registered for the preset's own `schemaVersion`. If that version is older than the page's `schemaVersion`, the parsed result is stored back under the current version. Every schema in the map must therefore produce data in the current format.

For example, to rename `higherTolerance` to `upperTolerance`:

1. Write the new schema and make it version `2`:

   ```tsx
   const laser1PresetDataSchemaV2 = z
     .object({
       targetDiameter: z.number(),
       lowerTolerance: z.number(),
       upperTolerance: z.number(),
     })
     .partial();

   type Laser1 = z.infer<typeof laser1PresetDataSchemaV2>;
   ```

2. Turn the version `1` entry into a migration: `z.preprocess` reshapes the old data, then the new schema validates it.

   ```tsx
   const laser1PresetDataSchemaV1: PresetSchema<Laser1> = z.preprocess(
     (old: any) => ({
       targetDiameter: old?.targetDiameter,
       lowerTolerance: old?.lowerTolerance,
       upperTolerance: old?.higherTolerance, // renamed field
     }),
     laser1PresetDataSchemaV2,
   );

   const schemas = new Map<number, PresetSchema<Laser1>>([
     [1, laser1PresetDataSchemaV1],
     [2, laser1PresetDataSchemaV2],
   ]);
   ```

3. Pass `schemaVersion={2}` to `PresetsPage` and update `previewEntries`, `applyPreset` and `toPresetData` to the new field.

Keep every older version in the map. A preset whose version has no schema shows "Unsupported Preset Version", and a preset that fails validation shows "Invalid Preset"; neither is loaded. When you add version `3`, change the version `1` and `2` entries so that they also produce the version `3` format.
