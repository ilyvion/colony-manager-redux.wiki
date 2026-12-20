When [AAAA](https://steamcommunity.com/sharedfiles/filedetails/?id=3264193512) is active, the area settings of the mod's jobs get an extra 'Use AAAA evacuation' toggle. When it's on and AAAA switches an area into danger mode, the job switches to AAAA's safe version of the area (e.g. 'Area#safe', using the suffix from AAAA's settings), and switches back once the danger has passed. Jobs with several areas also get a toggle for all of them at once, and the Job Defaults tab sets which toggles new jobs start with. Each switch adds an entry to the job's log listing the areas it moved, and any area that has no safe version and was left as it is. Your own jobs' areas can get the same toggle by adding a job comp to your `ManagerDef`; no code is needed.

## Adding the toggle to your job's areas

Since the comp only exists while AAAA is active, add it with a patch that only applies then. AAAA's package id is `seekiworksmod.no17`:

```xml
<Patch>
    <Operation Class="ilyvion.Laboratory.PatchOperationFindModById">
        <mods>
            <li>seekiworksmod.no17</li>
        </mods>
        <match Class="PatchOperationAdd">
            <xpath>Defs/ColonyManagerRedux.ManagerDef[defName="MyCustomManager"]/jobComps</xpath>
            <value>
                <li Class="ColonyManagerRedux.AAAA.Core.CompProperties_AAAAManagerJob">
                    <fields>
                        <li>
                            <sectionColumn>MyJob.Options</sectionColumn>
                            <section>Area</section>
                            <jobAreaFieldName>Area</jobAreaFieldName>
                            <scribeLabelPrefix>area</scribeLabelPrefix>
                        </li>
                    </fields>
                </li>
            </value>
        </match>
    </Operation>
</Patch>
```

The xpath needs your `ManagerDef` to have a `jobComps` list; add an empty `<jobComps />` to it if it has no job comps of its own.

Each entry in `fields` is one area setting of your job:
* `jobAreaFieldName`: The name of the field on your job that holds the area. It must be a field (not a property) of type `Area`, or a collection of `Area`s for jobs with several areas. Required.
* `sectionColumn` and `section`: The column and section names your [`ManagerTab`](ManagerTab#sections) passes to `DrawSection` for the section that draws this area's selector. The toggle is drawn at the end of that section. Required.
* `scribeLabelPrefix`: A prefix for the names the toggle's state is saved under; unique per field. Required.
* `defaultValue`: Whether the toggle starts on, until a player changes the job type's default in the Job Defaults tab (see below). `false` by default.
* `hideIfFieldWithNameIsFalse` and `hideIfFieldWithNameIsTrue`: The name of a `bool` field or property on your job; the toggle is hidden while it's `false` (or `true`). Use this when the area only applies while some other option is on, or, with a property, when it depends on something your job works out, such as whether its animals can be restricted. A field can set both, and is hidden if either says so.
* `showIfFieldWithName` and `showIfFieldValue`: The name of a field on your job, and a value; the toggle is shown only while the field's value, as text (`ToString()`), is that value. Use this when your tab only draws the area's section for one value of a field, like a job type enum. For an enum field, the value must be one of its members. The two must be set together.
* `toggleLabelKey` and `toggleTooltipKey`: Translation keys for the toggle's label and tooltip, for when the default 'Use AAAA evacuation for area(s)' doesn't fit. The label is also used in the Job Defaults tab, where all of a job type's toggles are listed together, so give each field its own label when your job has more than one area.

While a field's toggle is hidden by the hide or show settings, danger mode doesn't switch its area, even if the toggle is on. An area already switched when its toggle becomes hidden is still switched back once the danger has passed.

Mistakes in these fields, like a field name that doesn't exist on the job or has the wrong type, are reported as errors in the log.

## Toggling all areas at once

For a job with several areas, the comp can also draw an 'Use AAAA evacuation for all areas' toggle, which turns on or off at once every area toggle the job currently shows, leaving the hidden ones (see the hide and show settings above) as they are. It's hidden while the job shows none of its area toggles, and drawn in a section of its own, headed 'AAAA evacuation', after the section you name with these two settings on the comp itself (next to `fields`), which must be set together:
* `allAreasSectionColumn`: The column name your `ManagerTab` passes to `DrawSection`.
* `allAreasAfterSection`: The name of the section to draw the toggle's section after. Pick one that's always shown.

```xml
<li Class="ColonyManagerRedux.AAAA.Core.CompProperties_AAAAManagerJob">
    <allAreasSectionColumn>MyJob.Options</allAreasSectionColumn>
    <allAreasAfterSection>JobType</allAreasAfterSection>
    <fields>
        ...
    </fields>
</li>
```

## Defaults for new jobs

The comp has [default settings](ManagerJobCompDefaultSettings): if your `ManagerDef` has a `managerDefaultSettingsClass`, the Job Defaults tab gets an 'AAAA evacuation' section for your job type, listing a toggle for each field (and one for all of them, when there's more than one), and new jobs start with the toggles set that way. The defaults start out as each field's `defaultValue`. Your `ManagerDefaultSettings` has to call `DoCompDefaultSettings` for the section to be shown; see [`ManagerDefaultSettings`](ManagerDefaultSettings#job-comp-defaults). Without a `managerDefaultSettingsClass`, new jobs use each field's `defaultValue`.

An array of `Area`s is switched in place, position by position. If its length changes while the job is on its safe areas (for example when a save made during danger mode is loaded with a version of your mod whose array is longer), only the positions the old and new arrays share are switched back, the others are left as they are, and a warning is logged.

The mod's own [patch](../blob/main/Integrations/AAAA/Common/Patches/ManagerJobAreaPatches.xml) is a complete example covering all of its jobs.
