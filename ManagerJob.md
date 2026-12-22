A `ManagerJob` is one configured task of your feature, like "keep 200 berries in stock" for foraging. The player creates jobs in your [`ManagerTab`](ManagerTab), and the manager colonist works through them in priority order whenever they're due for an update.

I recommend looking at the [`ManagerJob`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerJobs) from the mod for complete examples; `ManagerJob_Foraging` is one of the smaller ones.

## Choosing a base class

Inherit from one of the generic flavors rather than the non-generic `ManagerJob` directly:
* `ManagerJob<TSettings, TWorkData>`, where `TSettings` is your [`ManagerSettings`](ManagerSettings) class and `TWorkData` is the type that carries information from the job's gather phase to its execute phase (see below).
* `ManagerJob<TSettings, TDefaultSettings, TWorkData>`, which additionally exposes a `ManagerDefaultSettings` property typed as your [`ManagerDefaultSettings`](ManagerDefaultSettings) class. Use this one if your `ManagerDef` sets `managerDefaultSettingsClass`.

If you have no `ManagerSettings` class of your own, use the abstract `ManagerSettings` base class itself as `TSettings`. The `ManagerSettings` and `ManagerDefaultSettings` properties throw if your `ManagerDef` doesn't register a class of that type.

The constructor must take the `Manager` as its first parameter:

```csharp
[CoroutineSettingsType]
public sealed class ManagerJob_MyJob
    : ManagerJob<ManagerSettings, ManagerDefaultSettings_MyJob, ManagerJob_MyJob.WorkData>
{
    public sealed class WorkData
    {
        public List<Plant> ToDesignate = [];
    }

    public ManagerJob_MyJob(Manager manager)
        : base(manager)
    {
        Trigger = new Trigger_Threshold(this, Trigger_Threshold.AccumulationOnlyOps);
    }

    public override IEnumerable<string> Targets => ...;
    public override WorkTypeDef? WorkTypeDef => WorkTypeDefOf.Growing;
    public override void CleanUp(ManagerLog? jobLog = null) => ...;

    [CoroutineSettingsMethod]
    protected override Coroutine GatherJobDataCoroutine(ManagerLog jobLog, AnyBoxed<WorkData?> data) => ...;

    [CoroutineSettingsMethod]
    protected override Coroutine ExecuteJobDataCoroutine(ManagerLog jobLog, WorkData data, Boxed<bool> workDone) => ...;
}
```

Jobs are created through the `ManagerDef` (`ManagerTab.MakeNewJob()` in a tab, or `manager.NewJob<T>(def)` elsewhere), not with `new`, since that's what sets up the job's def and comps. Extra arguments passed to either are passed on to the constructor after the `Manager`.

## Doing the work: gather and execute

When the manager colonist works on a job, the job's work is split into two phases:
* `GatherJobDataCoroutine` runs as soon as the colonist starts working at the manager station. It decides what needs to be done (find candidate targets, sort them, work out how many designations to add or remove) **without changing anything in the game**, and puts its decisions in `data.Value`. Leaving `data.Value` as `null` means there's nothing to do, and the execute phase is skipped.
* `ExecuteJobDataCoroutine` runs near the end of the colonist's work and applies the decisions in `data`. Set `workDone.Value = true` if the job actually changed something; if it didn't, the manager moves on to the next job in the same work session.

Because the gather phase only decides, it leaves nothing half-done in the game if it's interrupted, and once the execute phase finishes, the colonist's work finishes right away.

When the colonist is interrupted (to eat or sleep, for example) or an AI manager loses power, both methods are paused where they are, and the next manager continues them. This can happen at any `yield return`, and up to one in-game day can pass before the work continues. So check that each target is still valid (still spawned, still allowed, not already designated) after a `yield return` and before acting on it, in the gather phase and in the execute phase. For a `Designation` you're about to delete, `designation.IsInGame()` tells you whether it still exists.

The paused work is discarded, and the job stays due, if:

* the job is deleted, suspended or forced to update (`Untouch()`)
* the player changes the job's settings
* the map is removed
* no manager continues it within one in-game day
* other work is started with `Manager.TryDoWork()` or `Manager.TryGatherWork()`
* the game is saved and loaded, unless your job [saves its work](#continuing-after-a-save-and-load)

Deleting or suspending a job also discards the work a manager is doing on it at that moment, in either phase. Forcing an update or changing the settings doesn't: the manager finishes what it's doing.

A coroutine that is discarded doesn't run any further, but its `finally` blocks do. If a job suspends or deletes itself from one of its phases, that phase stops at its next `yield return`. `JobTracker.IsRunningJobs` is `false` while work is paused, and `JobTracker.HasPausedRun` is `true`.

Managers may work on one job for as long as the player's 'Time limit for working on a job' setting allows, which is 12 in-game hours by default; `ColonyManagerReduxMod.Settings.JobTimeLimitTicks` has it in ticks, with 0 meaning no limit. Both phases count together, but not the time the work is paused or gathered work waits for the colonist's progress. A job that goes over the limit is stopped, which discards its work, and waits for its next update interval. If its next run goes over the limit too, the job is suspended and shows the player why. A run that finishes within the limit, or unsuspending the job, clears that count. So make sure your job can finish well within the limit on a large map, also when the player has lowered the [performance settings](Performance-settings). The limit only works on a coroutine that yields; one that never does freezes the game, like any other method that never returns.

To find out whether the player changed the settings, the mod compares what [`ExposeData()`](#lifecycle-and-saving) saves when the job is exported, so most jobs need to do nothing. If your job has settings it doesn't export, such as references to buildings or pawns, return them from `SettingsLeftOutOfExport`:

```csharp
public override IEnumerable<object?> SettingsLeftOutOfExport => [Master, Trainer];
```

Conversely, only save values that change by themselves, such as recorded history, when `Manager.ScribeSameGameData` is `true`. Otherwise paused work on the job is always discarded.

Both methods are coroutines from ilyvion's Laboratory and can spread their work over several ticks: `yield return new ResumeAfterTicks(n)` pauses, and `yield return otherCoroutine.ResumeWhenOtherCoroutineSucceeds()` runs another coroutine to completion. If that coroutine throws, the waiting one fails with the same exception; `ResumeWhenOtherCoroutineIsCompleted()` resumes regardless, so with it a failure in the other coroutine goes unnoticed. Use the [performance settings](Performance-settings) to decide how often to pause.

This is what the two phases can look like for a job that marks plants for harvesting. To keep it short, it leaves out counting how many plants are needed to reach the threshold's target, and removing designations:

```csharp
private List<Designation> _designations = [];

private bool CanDesignate(Plant plant) =>
    plant.Spawned
    && plant.HarvestableNow
    && Manager.map.designationManager.DesignationOn(plant) == null;

[CoroutineSettingsMethod]
protected override Coroutine GatherJobDataCoroutine(ManagerLog jobLog, AnyBoxed<WorkData?> data)
{
    if (!Trigger!.State)
    {
        yield break;
    }

    var operationsPerTick = ColonyManagerReduxMod.Settings.GetOperationsPerTickForCoroutine(
        (Func<ManagerLog, AnyBoxed<WorkData?>, Coroutine>)GatherJobDataCoroutine
    );
    var ticksBetweenOperations = ColonyManagerReduxMod.Settings.GetTicksBetweenOperationsForCoroutine(
        (Func<ManagerLog, AnyBoxed<WorkData?>, Coroutine>)GatherJobDataCoroutine
    );

    WorkData workData = new();
    var i = 0;
    // A copy, since the game's own list can change while the coroutine waits.
    foreach (var plant in Manager.map.listerThings.AllThings.OfType<Plant>().ToList())
    {
        if (CanDesignate(plant))
        {
            workData.ToDesignate.Add(plant);
        }

        if (++i % operationsPerTick == 0)
        {
            yield return new ResumeAfterTicks(ticksBetweenOperations);
        }
    }

    if (workData.ToDesignate.Count > 0)
    {
        data.Value = workData;
    }
}

[CoroutineSettingsMethod]
protected override Coroutine ExecuteJobDataCoroutine(ManagerLog jobLog, WorkData data, Boxed<bool> workDone)
{
    var operationsPerTick = ColonyManagerReduxMod.Settings.GetOperationsPerTickForCoroutine(
        (Func<ManagerLog, WorkData, Boxed<bool>, Coroutine>)ExecuteJobDataCoroutine
    );
    var ticksBetweenOperations = ColonyManagerReduxMod.Settings.GetTicksBetweenOperationsForCoroutine(
        (Func<ManagerLog, WorkData, Boxed<bool>, Coroutine>)ExecuteJobDataCoroutine
    );

    var i = 0;
    foreach (var plant in data.ToDesignate)
    {
        // A lot can have happened to the plant since it was gathered.
        if (!CanDesignate(plant))
        {
            continue;
        }

        Designation designation = new(plant, DesignationDefOf.HarvestPlant);
        Manager.map.designationManager.AddDesignation(designation);
        _designations.Add(designation);
        jobLog.AddDetail("MyMod.Designated".Translate(plant.LabelShort), plant);
        workDone.Value = true;

        if (++i % operationsPerTick == 0)
        {
            yield return new ResumeAfterTicks(ticksBetweenOperations);
        }
    }
}
```

Don't loop over a list that something else can change, such as one of the game's own, with a `yield return` inside the loop. If the list changes while the coroutine waits, the loop throws and the job is suspended. Loop over a copy, as above.

`ManagerLog jobLog` is the log entry for this run, shown in the logs tab. Use `jobLog.AddDetail(text, targets)` to record what the job did; the targets become clickable in the log.

A job that throws from any of its methods is suspended and the exception is shown in its tab, without affecting other jobs. The exception's text is saved with the game; after loading, `CausedException` is a stand-in that holds that text, not an exception of the original type.

> [!NOTE]
> `TryDoJobCoroutine`, the single-phase method jobs used to override, still works but is obsolete and will be removed. A job that overrides it instead of the two phases has all its work run in the execute phase.

## Continuing after a save and load

By default, a job a manager was in the middle of starts over when the save is loaded: it's still due, so the next manager gathers again. If gathering is slow, you can let the job keep its decisions by implementing `IExposable` on its work data class. When the game is saved after the gather phase has finished, the work data is saved too. After loading, the next manager continues with the execute phase, without gathering again. Work that is still being gathered is never saved.

The position inside your coroutine isn't saved. `ExecuteJobDataCoroutine` runs again **from the top** with the loaded work data, even if it was halfway through when the game was saved. So only opt in if every step of it is safe to repeat:

* Skip a decision that has already been applied or is no longer valid, without logging anything. Check the game itself for this: is the plant already designated, is the designation already gone? Check that the reason for the change still holds too, since it may have been applied and completed before the save: a berry bush that was designated and then harvested is still there, without a designation, and shouldn't be designated again until it has regrown.
* If the game can't tell you whether a decision has been applied, remove it from the work data in the same step that applies it, before the next `yield return`. What is saved is then only what remains to be done. `ManagerJob_Production` does this, since colonists work down a bill's repeat count after the job has set it.
* Don't add, spend or count anything twice. Set values rather than toggling them.
* `workDone` and `jobLog` are saved along with the work data, so they still hold what was done and logged before the save. If you log something that isn't tied to a change, such as 'nothing to do', save a flag in the work data that says you have.

The execute phase of the [example above](#doing-the-work-gather-and-execute) is already safe to repeat: `CanDesignate` skips plants that have been designated, and plants that have been harvested and haven't regrown. So all that job needs is work data that can be saved:

```csharp
public sealed class WorkData : IExposable
{
    public List<Plant> ToDesignate = [];

    public void ExposeData()
    {
        if (Scribe.mode == LoadSaveMode.Saving)
        {
            // A copy, since the execute phase may be in the middle of the list.
            var toSave = ToDesignate.Where(p => p.Spawned).ToList();
            Scribe_Collections.Look(ref toSave, "toDesignate", LookMode.Reference);
            return;
        }

        Scribe_Collections.Look(ref ToDesignate, "toDesignate", LookMode.Reference);
        if (Scribe.mode == LoadSaveMode.PostLoadInit)
        {
            ToDesignate ??= [];
            ToDesignate.RemoveAll(p => p == null);
        }
    }
}
```

Some things to know when saving work data:

* The class needs a parameterless constructor, which can be private.
* The game can be saved while your execute phase is partway through, and it carries on afterwards. So don't change the work data in `ExposeData()` when saving.
* Leave out things that are gone when saving, and drop references that are `null` after loading.
* A `Designation` can't be saved by reference. Save its target and def, and look it up in `PostLoadInit` with `Utilities.FindGameDesignation(target, def, map)`.
* Things whose def has `saveCompressible` set, such as natural rock and rock chunks, usually can't be saved by reference either. Save their cell and def, and look them up in your execute phase: they aren't on the map yet in `PostLoadInit`.
* If any part of loading the work data throws, or your mod's class is gone, the work is dropped with a warning and the job starts over. If you change what the work data means in an update, save a version number in it and throw from `ExposeData()` when it's one you can't read.

The reasons for discarding paused work still apply after loading, as do the time limit and the one in-game day it can stay paused. Work isn't saved in exports and templates, or when moving to another map on a gravship. `ManagerJob_Hunting`, `ManagerJob_Forestry`, `ManagerJob_Foraging`, `ManagerJob_Mining`, `ManagerJob_Production` and `ManagerJob_Livestock` are complete examples.

## Members to implement

* `Targets`: Labels of what the job works on, e.g. the allowed plants. The tab shows them under the job's name. Call `Notify_TargetsChanged()` whenever the set changes, since the joined label is cached.
* `WorkTypeDef`: The work type colonists use to carry out the job's designations, or `null`. The overview tab uses it to list the colonists doing that work.
* `CleanUp(ManagerLog? jobLog)`: Remove the job's outstanding designations. It's called when the job is deleted; the mod's own jobs also call it from their execute phase when they become completed, so leftover designations don't push the stock past the target. The protected helpers `CleanUpDesignations`, `CleanDeadDesignations`, `PlanDisallowedDesignations` and `ExecuteDisallowedDesignations` cover the usual cases for a job that keeps a `List<Designation>`.

## Triggers and job state

Set `Trigger` in the constructor. `Trigger_Threshold` is the trigger the mod's own jobs use: a target count, a comparison (less than, equal to, and so on), a thing filter and optionally a stockpile, with the configuration UI drawn by `DrawTriggerConfig` and progress bars drawn in the job list. Pass `Trigger_Threshold.AccumulationOnlyOps` to its constructor if your job can only add to the stock, not remove from it, so the "greater than" comparison isn't offered. In your gather phase:
* `Trigger.State` is `true` while the job still has work to do.
* `GetDirective(count)` says whether the count should go up, down or stay as it is, which is what to use for comparisons other than "less than".
* `Trigger_Threshold.State` and `GetCurrentCount()` throw if counting the items failed, so the job is suspended instead of working from a wrong count.
* `AllOps` and `AccumulationOnlyOps` both let the player pick 'No threshold' (`Ops.NoThreshold`), which keeps the job active whatever the count is. `State` is then always `true`, `DoesCountMeetTarget(count)` always `false` and `GetDirective(count)` always `Increase`, so a job that uses those needs nothing more. If your job reads `TargetCount` itself, check `HasThreshold` first, since the target doesn't apply without a threshold. `TargetLabel` and `TargetCountLabel` say 'no threshold' in place of the target, for your labels and logs. No progress bar is drawn for a job without a threshold, only its tooltip with the current count. To not offer it, pass your own list of `Ops` to the constructor.
* `CountInstalledBuildings` says whether installed buildings are counted, not just packed ones. `DrawTriggerConfig` draws a toggle for it when the threshold filter allows a building (`AllowsBuildings`); if you draw the threshold settings yourself, call `DrawCountInstalledBuildingsToggle(ref pos, width)`. If your job counts items itself with `Utilities.CountProducts`, `TryCountProducts` or `CountProductsCoroutine`, pass the setting as `countInstalledBuildings`. Without that argument, installed buildings are counted when `countAllOnMap` is set.

A custom trigger can derive from the abstract `Trigger` class.

Set `JobState` to `ManagerJobState.Completed` when the trigger is satisfied, and back to `Active` when it isn't. If your job cleans up when it becomes completed, set `Completed` in the execute phase, after cleaning up: gathered work can be discarded before it's executed, and a job that is already completed by then wouldn't clean up on its next run. A completed job is shown with a stamp in the job list, and its runs aren't logged until it becomes active again.

## Lifecycle and saving

* `PostMake()`: Called once after a new job is created. Copy your default settings into the job here.
* `ExposeData()`: Call `base.ExposeData()` first. A job is saved in three situations: normal saving and loading; moving to another map on a gravship, where `Manager.ScribeSameMapData` is `false`; and importing, exporting, applying a job template or copying a job with a tab's "Copy" button, where `Manager.ScribeSameGameData` is also `false`. Only save references to things, areas, stockpiles and designations when `Manager.ScribeSameMapData` is `true`. Save game-specific values such as tick timestamps only when `Manager.ScribeSameGameData` is `true`. `Utilities.Scribe_AreaByLabel` and `Utilities.Scribe_AreasByLabel` save areas by name otherwise, so they're restored on a map that has areas with the same names. `Utilities.Scribe_Designations(ref _designations, Manager.map)` saves the designations your job has placed.
* `PreExport()`/`PostExport()` and `PreImport()`/`PostImport()`: Called around export and import, e.g. to drop allowed targets that don't exist in the game being imported into. Copying a job with a tab's "Copy" button calls only `PreExport()`/`PostExport()`. An exception thrown from `PreExport()` or `PostExport()` is logged and the job is still exported.
* `FinalizeInit()`: Called when the map finishes loading.
* `Tick()`: Called every tick while the job isn't suspended. Keep it cheap.
* `Notify_AreaRemoved(Area area)`: Called when an area is deleted, so the job can stop using it. An exception thrown from it is logged without stopping other jobs or the job's comps from being notified.

## Other members you can override

* `IsTransferable`: Whether the job can be exported, saved in templates and carried on gravships. Defaults to `true`.
* `IsUnusedAutoCreatedJob`: Whether your mod created the job automatically and it isn't in use yet. When a gravship lands, such a job never makes the game ask which jobs to keep, whether it's the map's or the gravship's, and isn't counted or listed when other jobs make the game ask. The gravship's is imported with the gravship jobs the player keeps, and the map's is replaced if those include a job of the same type. Launching a gravship without a manager database doesn't warn that such a job will be left behind. Save what it's computed from when `Manager.ScribeSameGameData` is `true`, so a gravship's copy of the job keeps it. Defaults to `false`. The Power job, for example, returns `true` until it first runs if it was created automatically:

  ```csharp
  public override bool IsUnusedAutoCreatedJob => _autoCreated && !HasBeenUpdated;
  ```
* `ExpectedAdditionalCount`: How much the job's pending designations will add to the trigger's count once they're done (e.g. wood on trees already marked for cutting). It's drawn as a dimmer part of the progress bar.
* `ExpectedAdditionalCountFailed`: Return `true` when counting `ExpectedAdditionalCount` failed, so it's the last count that worked; the UI then marks it with a red '?'. If the count comes from a `MultiTickCachedValue`, return its `IsFailed`.
* `Label`, `IsValid`, `IsCompletedTooltip`, `IsSuspendedTooltip`, `IsSuspendedDueToExceptionTooltip`, `MaxUpperThreshold`, `UpdateInterval`.

  `IsSuspendedDueToExceptionTooltip` is also shown for a job suspended for going over the player's time limit, for which the default text says that it took too long. If you draw your own job list, use `CausedExceptionTooltip` for the tooltip of a job's row: it explains why the job was suspended in either case, and is `null` if there's nothing to explain.

  An `UpdateInterval` you create yourself takes its label either as a string or as a function that is called each time the label is read. Pass a function for a translated label, so it follows the player's language:

  ```csharp
  new UpdateInterval(GenDate.TicksPerDay * 3, () => "MyMod.EveryThreeDays".Translate())
  ```

## Useful helpers

* `GetThingsSorted`/`GetTargetsSorted` filter and sort candidates by a score that can depend on their distance from the colony, spread over several ticks.
* `IsReachable(thing, pathEndMode, danger)` checks whether any free colonist can reach a target, honoring the job's reachability setting.
* `Distance(thing, source)` uses path-based distance when the player has turned that on for the job.
* `CompOfType<T>()`, `CompsOfType<T>()` and `ForAllCompsOfType<T>(action)` find the job's [comps](ManagerJobComp).
