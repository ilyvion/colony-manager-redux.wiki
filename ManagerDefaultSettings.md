`ManagerDefaultSettings` holds the default values a newly created job of your manager feature starts with (target counts, culling behavior, threshold settings, and similar). Unlike [`ManagerSettings`](ManagerSettings), it does not derive from `Tab` and is never a top-level settings tab on its own — instead, every manager feature that sets `managerDefaultSettingsClass` on its `ManagerDef` gets a left-list entry in the single, shared "Job Defaults" tab in the mod settings window, and its `DoTabContents(Rect inRect)` is rendered in that tab's right-hand pane when selected.

To use it:
* Create a class deriving from `ManagerDefaultSettings`, holding the fields that should seed a new job's values, and overriding `DoTabContents` to render the UI for editing them.
* Set `managerDefaultSettingsClass` on your `ManagerDef` to that class.
* In your `ManagerJob`'s `PostMake()`, read the values from the `ManagerDefaultSettings` property (available via the `ManagerJob<TSettings, TDefaultSettings, TWorkData>` generic, see [`ManagerJob`](ManagerJob)) and copy them into the job instance.

I recommend looking at the [`ManagerDefaultSettings`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerJobs/Settings) from the mod (e.g. `ManagerDefaultSettings_Foraging`, `ManagerDefaultSettings_Mining`) for complete examples, including `ManagerDefaultSettings_Livestock`, which additionally hosts a nested tab strip for per-animal overrides within its own `DoTabContents`.

A manager feature can have both a `ManagerSettings` (for genuine global settings) and a `ManagerDefaultSettings` (for new-job defaults) at the same time — they're independent and optional.
