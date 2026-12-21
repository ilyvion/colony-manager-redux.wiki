Colony Manager Redux explains itself through the game's learning helper, the list of lessons in the top right corner of the screen. Your feature's tab can have a lesson too.

A lesson is a regular `ConceptDef` from the base game. Name it in your [`ManagerDef`](Adding-a-custom-manager-feature#the-managerdef)'s `managerTabConceptDef`:

```xml
<ColonyManagerRedux.ManagerDef>
    <defName>MyCustomManager</defName>
    ...
    <managerTabConceptDef>MyCustomManagerTabLesson</managerTabConceptDef>
</ColonyManagerRedux.ManagerDef>

<ConceptDef ParentName="CMR_TabLessonBase">
    <defName>MyCustomManagerTabLesson</defName>
    <label>Manager tab: My custom job</label>
    <helpText>What the tab is for, and the few settings a new player needs to know about.</helpText>
    <highlightTags>
        <li>MainTab-ColonyManagerRedux_Manager-Closed</li>
        <li>ColonyManagerRedux-Tab-MyCustomManager-NotCurrent</li>
        <li>ColonyManagerRedux-Section-Threshold</li>
    </highlightTags>
</ConceptDef>
```

`CMR_TabLessonBase` sets the priority the mod's own tab lessons use, and `needsOpportunity`, which keeps the lesson from being offered before the player has opened your tab.

The lesson is offered when the player opens the tab. It counts as learned after they have opened the tab ten times. In a `ManagerTab<TJob>` that uses `DrawManageDeleteButton`, each click on "Manage" counts for four of those. Players can also mark a lesson as learned themselves, and no lessons are offered to players who have turned the learning helper off.

## Highlights

While the player reads a lesson, the parts of the screen named in its `highlightTags` pulse. A tag that isn't on screen is ignored, so list every step on the way to your tab. These are the tags of the manager window:

* `MainTab-ColonyManagerRedux_Manager-Closed`: The button that opens the manager window, while it's closed.
* `ColonyManagerRedux-Tabs-Left`, `ColonyManagerRedux-Tabs-Middle` and `ColonyManagerRedux-Tabs-Right`: The three areas of tab icons.
* `ColonyManagerRedux-Tab-<defName>-NotCurrent`: The icon of the tab of the `ManagerDef` with that `defName`, while another tab is open.
* `ColonyManagerRedux-JobList` and `ColonyManagerRedux-NewJobButton`: The job list and the "New job" button drawn by [`ManagerTab.DoTabContents`](ManagerTab#layout).
* `ColonyManagerRedux-ManageButton`: The "Manage" button drawn by `DrawManageDeleteButton`.
* `ColonyManagerRedux-Section-<section>`: The section drawn by [`DrawSection`](ManagerTab#sections) with that section name, in any tab.
* `ColonyManagerRedux-UpdateInterval` and `ColonyManagerRedux-JobOrder`: The update interval and the order arrows of every job in a job list.

To highlight something else in your tab, call the base game's `UIHighlighter.HighlightOpportunity(rect, "MyMod-MyTag")` right after drawing it, and use that tag in your lesson.
