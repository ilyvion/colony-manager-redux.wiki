Job comps add behavior to manager jobs the same way `ThingComp`s add behavior to things. They're listed in a `ManagerDef`'s `jobComps`, and every job made from that def gets one instance of each. Since they can be added to a `ManagerDef` with an XML patch, they can also extend another mod's manager features, including the ones that come with Colony Manager Redux.

## Writing a job comp

A job comp is a pair of classes: properties deriving from [`ManagerJobCompProperties`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerJobCompProperties.cs), which hold the comp's XML configuration, and the comp itself, deriving from [`ManagerJobComp`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerJobComp.cs). If the comp needs no configuration, use `ManagerJobCompProperties` itself and set `compClass` in XML:

```xml
<jobComps>
    <li>
        <compClass>My.Custom.MyJobComp</compClass>
    </li>
    <li Class="My.Custom.CompProperties_MyOtherJobComp">
        <someSetting>5</someSetting>
    </li>
</jobComps>
```

```csharp
public sealed class CompProperties_MyOtherJobComp : ManagerJobCompProperties
{
    public int someSetting;

    public CompProperties_MyOtherJobComp() => compClass = typeof(MyOtherJobComp);
}

public sealed class MyOtherJobComp : ManagerJobComp
{
    public new CompProperties_MyOtherJobComp Props => (CompProperties_MyOtherJobComp)base.Props;

    protected override void CompTick() { ... }
}
```

A `ManagerDef` can't have two job comps of the same `compClass`. Override `ConfigErrors(ManagerDef parentDef)` on your properties class to report problems with its configuration, calling the base method too.

A comp's `Parent` is the job it belongs to. From the job, use `CompOfType<T>()`, `CompsOfType<T>()` or `ForAllCompsOfType<T>(action)` to find its comps.

## Default settings

Set `defaultSettingsClass` on your properties class to give the comp defaults that players can change in the Job Defaults tab, and that new jobs start with. The comp reads them from its `DefaultSettings` property, usually in `PostMake()`. See [`ManagerJobCompDefaultSettings`](ManagerJobCompDefaultSettings).

## Members you can override

* `Initialize()`: Called when the comp is created, after `Props` is set. This includes comps of jobs that are loaded, so it's not the place to apply default settings.
* `PostMake()`: Called once on a newly made job, after the job's own `PostMake()`, but not on jobs that are loaded, copied or imported. Copy your [default settings](ManagerJobCompDefaultSettings) into the comp here. An exception thrown from it is logged without stopping the job or its other comps from being made.
* `CompTick()`: Called every tick while the job isn't suspended.
* `PostExposeData()`: Called from the base `ManagerJob.ExposeData()`. The same [rules about what to save when](ManagerJob#lifecycle-and-saving) apply.
* `FinalizeInit()`: Called when the map finishes loading, after the job's own `FinalizeInit()`.
* `Notify_AreaRemoved(Area area)`: Called when an area is deleted, after the job's own [`Notify_AreaRemoved`](ManagerJob), so a comp that keeps its own references to areas can stop using it. It's called even if the job's override doesn't call `base` or throws. An exception thrown from it is logged without stopping the job's other comps or other jobs from being notified.
* `PreRenderSection`/`PostRenderSection` and `RenderSectionPrefix`/`RenderSectionPostfix`: Called around every section a [`ManagerTab<TJob>`](ManagerTab#sections) draws with `DrawSection`, with the section's column and section names, so a comp can draw extra content before or after specific sections. The prefix and postfix are drawn inside the section and return the height they used; the pre and post render methods run outside it.

## Custom rendering in the overview and import/export tabs

`CompProperties_DrawOverviewListEntry` and `CompProperties_DrawExportListEntry` let a job change how its row is drawn in the overview tab and in the import/export tab respectively. Both take a `workerClass` and a `takeOverRendering` flag:

```xml
<li Class="ColonyManagerRedux.CompProperties_DrawOverviewListEntry">
    <workerClass>My.Custom.ManagerTab_MyJob+DrawOverviewListEntryWorker</workerClass>
</li>
```

* For the overview tab, derive the worker from `DrawOverviewListEntryWorker<TJob>`. With `takeOverRendering` off (the default), the tab draws the row as usual, but first calls the worker's `ChangeDrawListEntryParameters` to adjust its parameters, e.g. to hide the progress bar. With `takeOverRendering` on, the worker's `DrawOverviewListEntry` draws the whole row instead.
* For the import/export tab, derive the worker from `DrawExportListEntryWorker<TJob>`, and turn `takeOverRendering` on; its `DrawExportListEntry` then draws the whole row instead of the tab.

`ManagerTab_Forestry` has an example overview worker.

`ManagerRenderComp<TProps>` and `ManagerRenderCompProperties<TComp, TWorker>`, the base classes of these two comps, can be used for your own comps that delegate to a worker class configured in XML.

## Comps that come with the mod

* [`CompProperties_ManagerJobHistory`](HistoryWorker): records job data over time and draws the history graph.
* `CompProperties_DrawOverviewListEntry` and `CompProperties_DrawExportListEntry`: see above.
* `CompProperties_ManagerJobOverview`: stores the job's manual group in the overview tab. It's added to every `ManagerDef` with a `managerJobClass` automatically; don't add it yourself.
