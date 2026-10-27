`ManagerSettings` holds settings that are global to your feature, rather than belonging to one job, for example `ManagerSettings_Power`'s 'auto-suspend the power job on non-home maps' or `ManagerSettings_Logs`'s 'keep log count'. It derives from `Tab`, so it shows up as its own tab in the Colony Manager Redux mod settings window, and it's saved with the mod's settings. If all you need is the default values a new job of your feature starts with, use [`ManagerDefaultSettings`](ManagerDefaultSettings) instead.

To use it:
* Create a class deriving from `ManagerSettings` with a parameterless constructor, holding your settings as fields.
* Override `DoTabContents(Rect inRect)` to draw the settings UI.
* Override `ExposeData()` to save your fields, calling `base.ExposeData()` first.
* Set `managerSettingsClass` on your `ManagerDef` to that class.

Your [`ManagerJob<TSettings, ...>`](ManagerJob) and [`ManagerTab<TJob, TSettings>`](ManagerTab) get it through their `ManagerSettings` property; anything else can use `ColonyManagerReduxMod.Settings.ManagerSettingsFor<T>(def)`.

Other members you can override:
* `Label`: The tab's name, from the `ManagerDef`'s label by default.
* `ShowSettingTab`: Whether the tab is shown. The tab is also hidden while the player has hidden your feature in the settings.
* `PostMake()`: Called after the settings object is created.

> [!NOTE]
> `DoPanelContents` is obsolete; override `DoTabContents` instead.

I recommend looking at the [`ManagerSettings`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerJobs/Settings) from the mod (`ManagerSettings_Logs`, `ManagerSettings_Power`, `ManagerSettings_Production`) for complete examples.

A manager feature can have both a `ManagerSettings` and a `ManagerDefaultSettings` at the same time; they're independent and optional.
