A `ManagerTab` is your feature's tab in the manager window. Each map's manager makes one instance of every feature's tab, so a tab can keep UI state such as the selected job or scroll positions.

I recommend looking at the [`ManagerTab`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerTabs) from the mod for complete examples; `ManagerTab_Foraging` is one of the smaller ones.

## Choosing a base class

* `ManagerTab<TJob>`, where `TJob` is your [`ManagerJob`](ManagerJob) class, is what a tab for a job type normally uses. Its job list shows only jobs of that type, `SelectedJob` gives you the selected job already cast to `TJob`, and its `DrawSection` method draws sections that [job comps](ManagerJobComp) can add to.
* `ManagerTab<TJob, TSettings>` additionally exposes a `ManagerSettings` property typed as your [`ManagerSettings`](ManagerSettings) class.
* `ManagerTab` is for tabs that don't belong to a job type, like the overview and logs tabs.

The constructor must take the `Manager` as its only parameter:

```csharp
public sealed class ManagerTab_MyJob(Manager manager) : ManagerTab<ManagerJob_MyJob>(manager)
{
    protected override void DoMainContent(Rect rect) { ... }
}
```

## Layout

By default, `DoTabContents` draws a "New job" button and the list of jobs on the left, with a search field above the list that keeps the jobs whose `GetMainLabel` or `GetSubLabel` matches, and calls `DoMainContent` with the rest of the space when a job is selected. When a tab is made, it also creates a new, unmanaged job and selects it, so the player can start configuring it right away. Override these to change that:
* `ShouldHaveNewJobButton`, `AllowJobDeselect`, `DoMainContentWhenNothingSelected` and `CreateNewSelectedJobOnMake`.
* `DoJobList`, `DrawNewJobButton` and `DoTabContents` itself.
* `DrawLocalListEntry`, `GetMainLabel` and `GetSubLabel`, which draw a job's row in the job list (the sub label defaults to the job's targets). The overview tab uses `GetMainLabel` and `GetSubLabel` too, and its search matches the job's label, the tab's label and `GetSubLabel`.
* `DrawOverviewDetails`, which draws the selected job's details in the overview tab. It draws the job's history graph by default.

A newly created job isn't managed until the player says so. In a `ManagerTab<TJob>`, call `DrawManageDeleteButton(rect)` to draw the button the mod's tabs use for this:
* For an unmanaged selected job, it draws a "Manage" button, which sets `IsManaged = true`, adds the job with `Manager.JobTracker.Add(job)`, calls `PostManageJob(job)` and then `Refresh()`.
* For a managed one, it draws a "Delete" button, which asks the player to confirm (Shift-click skips that) and then deletes the job with `Manager.JobTracker.Delete(job)`. If the job is still the selected one, it calls `PostDeleteSelectedJob()`, which selects a new job from `MakeNewJob()` by default. Then it calls `Refresh()`.
* For a managed one, it also draws a "Copy" button one button width to the left of the rect, so leave that space free in your tab's layout. "Copy" selects a new, unmanaged job with the selected job's settings, which the player can change before clicking "Manage". The copy is made the way exporting and importing the job would make it: your job's `ExposeData` runs with `Manager.ScribeSameGameData` and `Manager.ScribeSameMapData` both `false`, between `PreExport` and `PostExport`. `PreImport` and `PostImport` aren't called, since the copy isn't added to the manager's jobs until the player manages it.

Override `PostManageJob` or `PostDeleteSelectedJob` to change what the tab shows afterwards. For example, the production tab selects nothing after a delete:

```csharp
protected override void PostDeleteSelectedJob() => Selected = null;
```

Override `AllowJobCopy` to leave the "Copy" button off, for example when a map can only have one job per target. The livestock tab, which has one job per animal kind, does:

```csharp
protected override bool AllowJobCopy => false;
```

### Sections

The mod's tabs lay out their settings as columns of sections:

```csharp
private const string OptionsColumn = "MyJob.Options";

protected override void DoMainContent(Rect rect)
{
    Widgets.DrawMenuSection(rect);

    Widgets_Section.BeginSectionColumn(rect, OptionsColumn, out var position, out var width);
    DrawSection(OptionsColumn, "Threshold", ref position, width, DrawThreshold, "ColonyManagerRedux.Threshold".Translate());
    DrawSection(OptionsColumn, "Area", ref position, width, DrawArea, "MyMod.Area".Translate());
    Widgets_Section.EndSectionColumn(OptionsColumn, position);
}

private float DrawArea(ManagerJob_MyJob job, Vector2 pos, float width) =>
    ColonyManagerRedux.AreaAllowedGUI.DoAllowedAreaSelectorsWithInvert(ref pos, width, ref job.Area, ref job.InvertArea, AreaPurpose.Colonists, 5, Manager);
```

A section's drawer function draws at the given position and returns the height it used. The column and section names identify the section to job comps, which can add content before and after it (this is how the [AAAA integration](AAAA-integration) adds its toggle under area sections), so keep them stable once released. Pass a method, not a lambda, as the drawer function, or pass an `id`; a lambda has no stable identity, and the mod logs a warning about it.

### Helpers

The mod's own UI helpers are public too, including:
* `Trigger_Threshold.DrawTriggerConfig` for a job's threshold settings. To show the current count in your own label or tooltip, use `Trigger_Threshold.CurrentCountLabel` and `WithCountFailureNote(tooltip)` rather than `GetCurrentCount()`, which throws if counting failed. If counting fails, these show the last count that worked, marked in red, plus a note in the tooltip. `CurrentCountLabel` and `GetCurrentCountForDisplay()` are cheap enough to call every frame: an expired count is refreshed by a coroutine across ticks, and the previous count is shown until it finishes. UI code that counts items itself should use `Utilities.TryCountProducts` instead of `CountProducts`, for the same reason. To show a count from a `MultiTickCachedValue<int>`, use its `CountLabel()` extension method, which marks the value the same way when its latest update failed; for any other count, `Utilities.CountLabel(count, failed)` and `Utilities.WithCountFailureNote(tooltip, anyCountFailed)` do the same.
* `AreaAllowedGUI` and `StockpileGUI` for area and stockpile selectors. Pass an area selector the [`AreaPurpose`](AreaFilter#area-purposes) of its area, so area filters can hide areas that aren't for it. To reserve room for `StockpileGUI.DoStockpileSelectors` before drawing it, use `StockpileGUI.SelectorsHeight(map)`; it's the same height `DoStockpileSelectors` returns.
* `Utilities.DrawToggle` and `Utilities.DrawToggleDefList` for checkbox rows and lists of defs to allow. Pass a `QuickSearchWidget` (kept in a field of your tab) as `DrawToggleDefList`'s `search` argument to draw a search field above the list that hides defs whose label doesn't match. To draw icons of your own on a row, pass a `drawExtraIcons` function: it gets the row's rect, the def and whether it's allowed, draws its icons right to left starting just left of the checkbox (the rect's rightmost `SmallIconSize + Margin`), and returns the x of its leftmost icon's left edge, or the rect's `xMax` if it drew none. The row's label ends left of that x, and a label that doesn't fit is cut short with its full text added to the row's tooltip. With the overload whose `drawExtraIcons` returns nothing, the label isn't kept clear of your icons.
* `DrawShortcutRows`, which draws an "All" row and one shortcut row per `ShortcutCategory<T>` (a label key, a tooltip key and a predicate) above a list of options. Rows that wouldn't toggle anything, or that would toggle the same options as the "All" row, are hidden, and the rows support the modifier clicks described in their tooltips.
* `CullingScrollList.DrawRow`, which skips drawing rows that are scrolled out of view.

## Other members you can override

* `Enabled` and `DisabledReason`: Whether the tab can be opened, and the tooltip shown when it can't (the power tab is disabled until power management is researched, among other things).
* `Label`: The tab's name, from the `ManagerDef`'s label by default.
* `PostMake()`: Called after the tab is made.
* `PreOpen()`/`PostOpen()` and `PreClose()`/`PostClose()`: Called when the player switches to or away from the tab, and when the manager window opens or closes while the tab is the current one.
* `PreSelect()`/`PostSelect()`: Called around a job being selected.
* `Tick()`: Called every tick.
* `Refresh()`: Called after the player reorders jobs, and by `DrawManageDeleteButton` after it adds, deletes or copies a job.
* `Notify_PawnsChanged()`: Called when the colony's pawns change.

## Saving

If a `ManagerTab` implements `IExposable`, it's deep-saved along with the map's manager, so if your tab needs to save data, simply implement `IExposable` for it.
