`ManagerDefaultSettings` holds the default values a newly created job of your manager feature starts with (target counts, culling behavior, threshold settings, and similar). Unlike [`ManagerSettings`](ManagerSettings), it doesn't get a settings tab of its own. Instead, every manager feature that sets `managerDefaultSettingsClass` on its `ManagerDef` gets an entry in the list on the left of the shared Job Defaults tab in the mod settings window, and its `DoTabContents(Rect inRect)` draws the right-hand side when that entry is selected. It's saved with the mod's settings.

To use it:
* Create a class deriving from `ManagerDefaultSettings` with a parameterless constructor, holding the fields that should seed a new job's values.
* Override `DoTabContents` to draw the UI for editing them.
* Override `ExposeData()` to save your fields, calling `base.ExposeData()` first.
* Set `managerDefaultSettingsClass` on your `ManagerDef` to that class.
* In your `ManagerJob`'s `PostMake()`, read the values from the `ManagerDefaultSettings` property (available on the `ManagerJob<TSettings, TDefaultSettings, TWorkData>` base class, see [`ManagerJob`](ManagerJob)) and copy them into the job.

```csharp
public sealed class ManagerDefaultSettings_MyJob : ManagerDefaultSettings
{
    public int DefaultTargetCount = 100;

    public override void DoTabContents(Rect inRect) { ... }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref DefaultTargetCount, "defaultTargetCount", 100);
    }
}

// In ManagerJob_MyJob:
public override void PostMake() =>
    ((Trigger_Threshold)Trigger!).TargetCount = ManagerDefaultSettings.DefaultTargetCount;
```

Anything other than your job can get the instance with `ColonyManagerReduxMod.Settings.ManagerDefaultSettingsFor<T>(def)`.

## Job comp defaults

A `ManagerDefaultSettings` also holds the [default settings of your job's comps](ManagerJobCompDefaultSettings), including comps other mods patch into your `ManagerDef`, like the [AAAA integration's](AAAA-integration). They're saved along with your own fields, as long as your `ExposeData()` calls `base.ExposeData()`. To show them, call `DoCompDefaultSettings(ref position, width)` inside the section column your `DoTabContents` draws, after your own sections; it draws a section for each:

```csharp
public override void DoTabContents(Rect inRect)
{
    Widgets_Section.BeginSectionColumn(inRect, "MyJob.Settings", out var position, out var width);
    Widgets_Section.Section(ref position, width, DrawTargetCount, "MyMod.DefaultTargetCount".Translate());
    DoCompDefaultSettings(ref position, width);
    Widgets_Section.EndSectionColumn("MyJob.Settings", position);
}
```

`CompDefaultSettings` lists them, and `CompDefaultSettingsFor(props)` finds the one for a comp's properties.

If an earlier version of your mod kept these defaults in its `ManagerSettings` class, override `MigrateFrom(ManagerSettings legacy)` to copy them over from the old settings object, returning `true` if `legacy` was of your old type. Keep the old `ManagerSettings` class around (no longer referenced by your `ManagerDef`) so the saved settings can still be loaded into it; once migrated, the old entry is no longer saved.

I recommend looking at the [`ManagerDefaultSettings`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerJobs/Settings) from the mod (e.g. `ManagerDefaultSettings_Foraging`, `ManagerDefaultSettings_Mining`) for complete examples, including `ManagerDefaultSettings_Livestock`, which additionally hosts a nested tab strip for per-animal overrides within its own `DoTabContents`.

A manager feature can have both a `ManagerSettings` (for genuine global settings) and a `ManagerDefaultSettings` (for new-job defaults) at the same time; they're independent and optional.
