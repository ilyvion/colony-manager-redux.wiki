A job's history graph, shown in the overview tab and wherever a tab draws it, is recorded by the `CompProperties_ManagerJobHistory` [job comp](ManagerJobComp). The comp records a value and a target for each of a list of chapters (the lines in the graph) at regular intervals, and asks a `HistoryWorker` you write for those values.

## Adding history to a job

```xml
<jobComps>
    <li Class="ColonyManagerRedux.CompProperties_ManagerJobHistory">
        <workerClass>My.Custom.ManagerJob_MyJob+History</workerClass>
        <chapters>
            <li>CM_HistoryStock</li>
            <li>CM_HistoryDesignated</li>
        </chapters>
    </li>
</jobComps>
```

The comp's fields are:
* `workerClass`: Your `HistoryWorker` class. Required.
* `chapters`: The `ManagerJobHistoryChapterDef`s to record, in order. Required.
* `periodShown`: The period the graph shows at first: `Day` (default), `Month` or `Year`.
* `yAxisSuffix`: A unit shown on the graph's y axis, like `W` for watts. Empty by default. It's read from the def when a save is loaded, so changing it also applies to jobs in existing saves.
* `drawOptions`: Whether the graph has an options button, which lets the player pick the period shown, show or hide the legend, copy the shown period's values to the clipboard as CSV and clear the job's history. `true` by default.
* `drawInlineLegend`: Whether the legend is drawn inside the graph at first. `true` by default.
* `allowTogglingLegend`: Whether the options button offers to show or hide the legend (only for graphs with more than one chapter). `true` by default.
* `drawTargetLine`: Whether the target line is drawn. `true` by default.

The player can turn history recording off in the mod settings, in which case nothing is recorded.

## Chapters

Each line in the graph is a `ManagerJobHistoryChapterDef`:

```xml
<ColonyManagerRedux.ManagerJobHistoryChapterDef>
    <defName>MyMod_HistoryStock</defName>
    <historyLabel Class="ColonyManagerRedux.TranslationHistoryLabel">
        <translationKey>MyMod.History.Stock</translationKey>
    </historyLabel>
    <color>(1, 1, 1)</color>
    <suffix>W</suffix>
</ColonyManagerRedux.ManagerJobHistoryChapterDef>
```

* `historyLabel`: The chapter's name in the legend. Required. `TranslationHistoryLabel` translates a key, so the label follows the player's language; `DirectHistoryLabel` (with a `direct` field) uses a fixed string. You can also derive your own label from `HistoryLabel`.
* `color`: The line's color.
* `suffix`: A unit shown after the chapter's values. Optional.

The mod's own chapters can be reused: `CM_HistoryStock`, `CM_HistoryDesignated`, `CM_HistoryCorpses`, `CM_HistoryChunks`, `CM_HistoryProduction`, `CM_HistoryConsumption`, `CM_HistoryBatteries`, and the livestock jobs' `CM_HistoryAdultMale`, `CM_HistoryAdultFemale`, `CM_HistoryJuvenileMale` and `CM_HistoryJuvenileFemale`.

## Writing the worker

Derive from `HistoryWorker<TJob>`, where `TJob` is your [`ManagerJob`](ManagerJob) class. On every update, the comp calls these coroutines once per chapter, and they report their result through the boxed value:
* `GetCountForHistoryChapterCoroutine(job, tick, chapterDef, count)`: The chapter's current value.
* `GetTargetForHistoryChapterCoroutine(job, tick, chapterDef, target)`: The chapter's target, drawn as the target line. Set it to 0 for chapters without one.

```csharp
[CoroutineSettingsType]
public sealed class History : HistoryWorker<ManagerJob_MyJob>
{
    [CoroutineSettingsMethod(HasOperationsPerTickSetting = false)]
    public override Coroutine GetCountForHistoryChapterCoroutine(
        ManagerJob_MyJob managerJob,
        int tick,
        ManagerJobHistoryChapterDef chapterDef,
        Boxed<int> count
    )
    {
        if (chapterDef == MyChapterDefOf.MyMod_HistoryStock)
        {
            yield return managerJob.TriggerThreshold
                .GetCurrentCountCoroutine(count)
                .ResumeWhenOtherCoroutineSucceeds();
        }
        else
        {
            count.Value = managerJob.DesignatedCount;
        }
    }

    public override Coroutine GetTargetForHistoryChapterCoroutine(
        ManagerJob_MyJob managerJob,
        int tick,
        ManagerJobHistoryChapterDef chapterDef,
        Boxed<int> target
    )
    {
        target.Value = chapterDef == MyChapterDefOf.MyMod_HistoryStock
            ? managerJob.TriggerThreshold.EffectiveTargetCount
            : 0;
        yield break;
    }
}
```

`Trigger_Threshold.EffectiveTargetCount` is the target count, or 0 while the job has no threshold, so no target is recorded for it.

Optionally, also override:
* `HistoryUpdateTick(job, tick)`: Called on the update tick, before any of the coroutines start.
* `HistoryUpdateCoroutine(job, tick)`: Runs before the per-chapter coroutines, e.g. to count things once for all chapters.
* `UpdatesMax` and `GetMaxForHistoryChapterCoroutine`: Set `UpdatesMax` to `true` to also record a maximum per chapter, which the power tab uses for its detailed legend.

History updates of all jobs run one at a time, spread over several ticks. If they take so long that the next update is due before the previous one has finished, the mod logs a warning and skips an update. If one of your worker's coroutines throws, the mod logs an error and records nothing for that update.

> [!NOTE]
> The non-coroutine `GetCountForHistoryChapter`, `GetTargetForHistoryChapter` and `GetMaxForHistoryChapter` are obsolete; override the coroutine versions instead.

The [`ManagerJob`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerJobs) from the mod each have a nested `History` (or `HistoryWorker`) class to look at.
