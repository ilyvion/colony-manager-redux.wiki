`ManagerJobCompDefaultSettings` holds the defaults a [job comp](ManagerJobComp) starts with on a newly made job. They're shown in the Job Defaults tab of the mod settings window, as a section of their own under the defaults of the comp's job type, and saved with the mod's settings as part of that job type's [`ManagerDefaultSettings`](ManagerDefaultSettings). Use them when your comp has settings of its own that players will want to set once for every new job, especially when the comp is patched into another mod's manager feature, whose `ManagerDefaultSettings` class you can't add fields to.

The mod's [AAAA integration](AAAA-integration) uses them for the 'Use AAAA evacuation' defaults of each job type.

## Writing one

* Create a class deriving from [`ManagerJobCompDefaultSettings`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerJobCompDefaultSettings.cs) with a parameterless constructor.
* Override `DoSettingsContents(Vector2 position, float width)` to draw its UI, returning the height used. It's drawn inside a section, so it doesn't need a background or header of its own.
* Override `Header` to give the section a header.
* Override `ExposeData()` to save its fields.
* Override `PostMake()` to set up a new instance. `Props`, the properties of the comp it belongs to, is set by then.
* Set `defaultSettingsClass` on your comp's properties to that class.
* In your comp's `PostMake()`, read the values from its `DefaultSettings` property and copy them into the comp.

```csharp
public sealed class CompProperties_MyJobComp : ManagerJobCompProperties
{
    public CompProperties_MyJobComp()
    {
        compClass = typeof(MyJobComp);
        defaultSettingsClass = typeof(MyJobCompDefaultSettings);
    }
}

public sealed class MyJobCompDefaultSettings : ManagerJobCompDefaultSettings
{
    public bool DefaultEnabled;

    public override string Header => "MyMod.MyJobComp".Translate();

    public override void ExposeData() =>
        Scribe_Values.Look(ref DefaultEnabled, "defaultEnabled");

    public override float DoSettingsContents(Vector2 position, float width)
    {
        Utilities.DrawToggle(ref position, width, "MyMod.Enabled".Translate(), "", ref DefaultEnabled);
        return Constants.ListEntryHeight;
    }
}

public sealed class MyJobComp : ManagerJobComp
{
    private bool _enabled;

    protected override void PostMake()
    {
        if (DefaultSettings is MyJobCompDefaultSettings defaults)
        {
            _enabled = defaults.DefaultEnabled;
        }
    }
}
```

A comp's `PostMake()` is only called on new jobs, not on jobs that are loaded, copied or imported, so changing the defaults never changes existing jobs.

## Where they live

The defaults are kept by the job type's `ManagerDefaultSettings`, so they only exist when the comp's `ManagerDef` has a `managerDefaultSettingsClass`. Without one, the comp's `DefaultSettings` is `null` and nothing is shown in the Job Defaults tab. From the job type's `ManagerDefaultSettings`, `CompDefaultSettings` lists them all and `CompDefaultSettingsFor(props)` finds the one for a comp's properties.

The job types that come with the mod draw them at the end of their Job Defaults page. If your own `ManagerDefaultSettings` should show them, call `DoCompDefaultSettings(ref position, width)` inside the section column your `DoTabContents` draws, after your own sections; see [`ManagerDefaultSettings`](ManagerDefaultSettings).

Two comps of the same `ManagerDef` can't name the same `defaultSettingsClass`; this, and a class that isn't a non-abstract subclass of `ManagerJobCompDefaultSettings`, is reported as a config error. When the saved settings hold defaults whose class no active mod defines (for example after the mod that added the comp was removed), they're dropped without an error, and missing ones are made fresh.
