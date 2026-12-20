The area selectors in the manager's tabs offer the map's areas that vanilla allows to be assigned (`Area.AssignableAsAllowed()`). An `AreaFilter` can hide more of them, depending on who the selector's area is for. Colony Manager Redux uses one to hide the areas [TD Enhancement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=3525414162) marks as not for colonists or not for animals.

## Area purposes

Each selector says who its area is for with an `AreaPurpose`:

* `Colonists`: an area colonists work in, such as a hunting, foraging, logging, mining or workbench area.
* `Animals`: an area animals are restricted to, such as the Livestock job's restriction, culling, milking, shearing and training areas.
* `Any`: an area that's for nobody in particular, such as the Livestock job's taming area and the Trading job's stock area.

Pass the purpose to the `AreaAllowedGUI` selector overloads that take one (see [`ManagerTab`](ManagerTab#sections)). The overloads without it use `Any`.

## Registering a filter

```xml
<ColonyManagerRedux.AreaFilterDef>
    <defName>MyMod_AreaFilter</defName>
    <filterClass>My.Custom.AreaFilter_MyAreas</filterClass>
</ColonyManagerRedux.AreaFilterDef>
```

An area is offered only if every registered filter allows it. If you register the filter only while another mod is active, put the def and the filter's assembly in a load folder behind that mod's package ID.

## Writing a filter

```csharp
public sealed class AreaFilter_MyAreas : AreaFilter
{
    public override bool Allows(Area area, AreaPurpose purpose) =>
        purpose != AreaPurpose.Animals || !MyAreaMarks.IsNotForAnimals(area);
}
```

* `Allows(area, purpose)`: Whether `area` may be offered in a selector for `purpose`. It's called for every purpose, `Any` included, and only for areas vanilla allows to be assigned.

A selector still shows the area its job has selected, even if a filter hides it, so the player can see it and choose another.

`AreaFilters.AssignableAreas(map, purpose)` returns the areas a selector for `purpose` offers, if you need them from your own code.

The mod's TD Enhancement Pack filter is [`AreaFilter_TDEnhancementPack`](../blob/main/Source/ColonyManagerRedux.TDEnhancementPack/AreaFilter_TDEnhancementPack.cs), registered in [`AreaFilter_TDEnhancementPack.xml`](../blob/main/Integrations/TDEnhancementPack/Common/Defs/AreaFilterDefs/AreaFilter_TDEnhancementPack.xml).
