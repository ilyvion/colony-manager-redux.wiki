Manager comps add behavior to the `Manager`, the map component that holds a map's manager jobs and tabs. They're listed in a `ManagerDef`'s `managerComps`, but unlike [job comps](ManagerJobComp), they don't belong to a job: every map's manager gets one instance of each manager comp from every `ManagerDef`. Use them for state or work that's shared by all of a feature's jobs on a map, like the livestock feature's caches of pawn data, or that isn't tied to a job at all, like the logs tab's log list.

## Writing a manager comp

Derive from [`ManagerComp`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerComp.cs), and list it in your `ManagerDef`:

```xml
<managerComps>
    <li>
        <compClass>My.Custom.MyManagerComp</compClass>
    </li>
</managerComps>
```

For configuration, derive a properties class from [`ManagerCompProperties`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerCompProperties.cs), set `compClass` in its constructor and use it with `<li Class="...">`, the same way as for job comps. A `ManagerDef` can't have two manager comps of the same `compClass`.

The comp's `Manager` is the manager it belongs to, and `Props` its properties. To find a comp, use `manager.CompOfType<T>()`, `manager.CompsOfType<T>()` or `manager.AllCompsForReading`; get a map's manager with `Manager.For(map)`. `CompOfType<T>` and `CompsOfType<T>` take any class or interface type, so a comp can be found by an interface it implements.

## Members you can override

* `Initialize()`: Called when the comp is created, after `Props` is set.
* `CompTick()`: Called every tick.
* `CompUpdate()`: Called every frame.
* `PostExposeData()`: Called when the manager is saved and loaded, after its jobs.
* `FinalizeInit()`: Called when the map finishes loading, after every job's `FinalizeInit()`.
* `Notify_JobDeleted(ManagerJob job)`: Called when a job on the manager is deleted, e.g. to drop references to it.

An exception thrown from `Initialize`, `CompTick`, `CompUpdate`, `PostExposeData` or `FinalizeInit` is logged without stopping the manager or other comps.

## Interfaces the manager looks for

* `IJobLogger`: The manager hands every job run's `ManagerLog` to each manager comp that implements this interface, through `AddLog`. This is how the logs tab's `LogsComp` collects its logs.

## Examples from the mod

* [`LogsComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerTabs/ManagerTab_Logs.LogsComp.cs) records job logs for the logs tab.
* [`LivestockCachesComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerJobs/ManagerJob_Livestock.LivestockCachesComp.cs) caches pawn data for the livestock jobs.
