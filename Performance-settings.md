Manager jobs spread their work over several ticks so they don't cause stutters. How much work is done before pausing, and how long to pause, is set in the Performance tab of the mod settings: globally, and, with the advanced settings turned on, for each individual operation. Your own coroutines can take part in this, so players can tune them the same way as the mod's own.

## Marking your coroutines

Put `[CoroutineSettingsType]` on the class, and `[CoroutineSettingsMethod]` on each coroutine method that should have its own settings:

```csharp
[CoroutineSettingsType]
public sealed class ManagerJob_MyJob : ManagerJob<ManagerSettings, MyWorkData>
{
    [CoroutineSettingsMethod]
    protected override Coroutine GatherJobDataCoroutine(ManagerLog jobLog, AnyBoxed<MyWorkData?> data)
    {
        var operationsPerTick = ColonyManagerReduxMod.Settings.GetOperationsPerTickForCoroutine(
            (Func<ManagerLog, AnyBoxed<MyWorkData?>, Coroutine>)GatherJobDataCoroutine
        );
        var ticksBetweenOperations = ColonyManagerReduxMod.Settings.GetTicksBetweenOperationsForCoroutine(
            (Func<ManagerLog, AnyBoxed<MyWorkData?>, Coroutine>)GatherJobDataCoroutine
        );

        var i = 0;
        // A copy, since the game's own list can change while the coroutine waits.
        foreach (var thing in Manager.map.listerThings.AllThings.ToList())
        {
            // ... look at thing ...

            if (++i % operationsPerTick == 0)
            {
                yield return new ResumeAfterTicks(ticksBetweenOperations);
            }
        }
    }
}
```

`GetOperationsPerTickForCoroutine` and `GetTicksBetweenOperationsForCoroutine` take the method as a delegate, and return the player's setting for that method if they've set one in the advanced settings, or the global setting otherwise. The cast to a `Func<...>` picks the right overload of the method.

The attribute isn't inherited, so mark each class and method that declares a coroutine, including nested classes such as your [`HistoryWorker`](HistoryWorker). Mark the helper coroutines your gather and execute phases call too, not just the phases themselves, so each kind of work can be tuned on its own.

If a method only uses one of the two settings, turn off the other one so it isn't shown, e.g. `[CoroutineSettingsMethod(HasOperationsPerTickSetting = false)]` for a method that only pauses between steps. `HasTicksBetweenOperationsSetting` does the same for the other setting. Turning off both is an error: the method is logged as an error and left out of the settings.

Pausing more often or for longer makes a job take longer, and managers stop working on a job that goes over the player's [time limit](ManagerJob#doing-the-work-gather-and-execute).

## Labels

Each marked method is listed in the advanced settings under a translated label whose key is `ColonyManagerRedux.PerformanceSettings.` followed by the method's full name (namespace, class and method name), encoded as an XML name. Add it to your mod's `Languages/English/Keyed`:

```xml
<ColonyManagerRedux.PerformanceSettings.My.Custom.ManagerJob_MyJob.GatherJobDataCoroutine>My job: Job data gathering</ColonyManagerRedux.PerformanceSettings.My.Custom.ManagerJob_MyJob.GatherJobDataCoroutine>
```

In the encoded name, the `+` between a nested class and the class it's in becomes `_x002B_`, e.g. `My.Custom.ManagerJob_MyJob_x002B_History.GetCountForHistoryChapterCoroutine`.
