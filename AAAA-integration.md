When [AAAA](https://steamcommunity.com/sharedfiles/filedetails/?id=3264193512) is active, the area settings of the mod's jobs get an extra 'Use AAAA evacuation' toggle. When it's on and AAAA switches an area into danger mode, the job switches to AAAA's safe version of the area (e.g. 'Area#safe', using the suffix from AAAA's settings), and switches back once the danger has passed. Each switch adds an entry to the job's log listing the areas it moved, and any area that has no safe version and was left as it is. Your own jobs' areas can get the same toggle by adding a job comp to your `ManagerDef`; no code is needed.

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
* `defaultValue`: Whether the toggle is on for new jobs. `false` by default.
* `hideIfFieldWithNameIsFalse` and `hideIfFieldWithNameIsTrue`: The name of a `bool` field on your job; the toggle is hidden while that field is `false` (or `true`). Use this when the area only applies while some other option is on.
* `toggleLabelKey` and `toggleTooltipKey`: Translation keys for the toggle's label and tooltip, for when the default 'Use AAAA evacuation for area(s)' doesn't fit.

Mistakes in these fields, like a field name that doesn't exist on the job or has the wrong type, are reported as errors in the log.

An array of `Area`s is switched in place, position by position. If its length changes while the job is on its safe areas (for example when a save made during danger mode is loaded with a version of your mod whose array is longer), only the positions the old and new arrays share are switched back, the others are left as they are, and a warning is logged.

The mod's own [patch](../blob/main/Integrations/AAAA/Common/Patches/ManagerJobAreaPatches.xml) is a complete example covering all of its jobs.
