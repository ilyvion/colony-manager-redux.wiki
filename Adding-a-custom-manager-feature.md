A manager feature is a tab in the manager window, usually together with a job type that the manager colonist works on. Each one is defined by a `ManagerDef`, which names the classes that make up the feature. The features that come with Colony Manager Redux are all defined this way, in their own assembly that only uses the public API, so this page and the ones it links to cover everything they use.

## Setting up your mod

* Reference `ColonyManagerRedux.dll` from the mod's `<version>/Assemblies` folder, and `0ilyvion.Laboratory.dll` from [ilyvion's Laboratory](https://github.com/ilyvion/ilyvion-laboratory), which Colony Manager Redux depends on and whose coroutine types its API uses. Don't copy either assembly into your own mod (in a `.csproj`, set `<Private>false</Private>` on the references). Both assemblies ship with an XML documentation file next to them, so your IDE can show the API's doc comments.
* Make your mod load after Colony Manager Redux, and list it as a dependency if your mod doesn't work without it:
  ```xml
  <modDependencies>
      <li>
          <packageId>ilyvion.colonymanagerredux</packageId>
          <displayName>Colony Manager Redux</displayName>
          <steamWorkshopUrl>steam://url/CommunityFilePage/3310027356</steamWorkshopUrl>
      </li>
  </modDependencies>
  <loadAfter>
      <li>ilyvion.colonymanagerredux</li>
  </loadAfter>
  ```
* The API's types live in the `ColonyManagerRedux` namespace. It also uses types from Laboratory, such as `Boxed<T>`. Its asynchronous methods return Laboratory's `IEnumerable<IResumeCondition>`, which the mod's code (and the examples on this wiki) refer to through an alias:
  ```csharp
  using ColonyManagerRedux;
  using ilyvion.Laboratory;
  using ilyvion.Laboratory.Coroutines;
  using Coroutine = System.Collections.Generic.IEnumerable<ilyvion.Laboratory.Coroutines.IResumeCondition>;
  ```

## The `ManagerDef`

```xml
<ColonyManagerRedux.ManagerDef>
    <defName>MyCustomManager</defName>
    <label>my custom job</label>
    <order>4269</order>
    <iconPath>UI/Icons/MyCustomIcon</iconPath>
    <iconArea>Middle</iconArea>
    <managerJobClass>My.Custom.ManagerJob</managerJobClass>
    <managerSettingsClass>My.Custom.ManagerSettings</managerSettingsClass>
    <managerDefaultSettingsClass>My.Custom.ManagerDefaultSettings</managerDefaultSettingsClass>
    <managerTabClass>My.Custom.ManagerTab</managerTabClass>
    <managerTabConceptDef>MyCustomManagerTabLesson</managerTabConceptDef>
    <jobComps>
        <li Class="ColonyManagerRedux.CompProperties_ManagerJobHistory">
            <workerClass>My.Custom.ManagerJob+History</workerClass>
            <chapters>
                <li>CM_HistoryStock</li>
                <li>CM_HistoryDesignated</li>
            </chapters>
        </li>
    </jobComps>
    <managerComps>
        <li>
            <compClass>My.Custom.ManagerComp</compClass>
        </li>
    </managerComps>
</ColonyManagerRedux.ManagerDef>
```

Class names are full type names. A nested class uses `+` between the outer and inner class names, as in `My.Custom.ManagerJob+History` above.

These fields are as follows:
* `label`: Used in various places to show the feature's name. Should be in lower-case; gets capitalized as required by the mod.
* `order`: Decides the order in which the manager icons show up in the manager window; lower numbers come first. The features from Colony Manager Redux use: overview 0, logs 5, hunting 300, forestry 400, livestock 500, foraging 600, resource gathering 700, production 750, power 800 and import/export 1000. To put your feature in a specific spot, pick a number between the two features you want it between. Otherwise, you can really pick any number.
* `iconPath`: The path to the texture used to represent your manager tab/job in the various parts of the manager window. Optional; defaults to a hammer icon.
* `iconArea`: Can be one of `Left`, `Middle` and `Right`. Optional; defaults to `Middle`. The manager window's icon bar is divided into those three sections; the left and right areas are meant for "specialty" tabs (the overview and logs are on the left, import/export is on the right), while regular job tabs go in the middle.
* `managerJobClass`: The [`ManagerJob`](ManagerJob) class of your feature. Optional, as not every feature has jobs; the overview, logs and import/export tabs don't.
* `managerSettingsClass`: The [`ManagerSettings`](ManagerSettings) class of your feature. Optional. These get their own tab in the Colony Manager Redux mod settings window, for settings that are global to your feature. It's up to you whether you put such settings there or in your own mod's settings.
* `managerDefaultSettingsClass`: The [`ManagerDefaultSettings`](ManagerDefaultSettings) class of your feature. Optional. Use it for the default values a newly created job of your feature starts with (target counts, culling behavior, thresholds, etc.); these are shown in the shared Job Defaults tab of the mod settings window rather than getting a tab of their own.
* `managerTabClass`: The [`ManagerTab`](ManagerTab) class of your feature. Unlike the other classes, this one is required, and each `ManagerDef` needs its own; two defs sharing a tab class is a config error. It's responsible for everything shown in your feature's tab in the manager window. Like the other three classes, it must be a non-abstract class; naming an abstract one, such as `ManagerTab` itself, is a config error.
* `managerTabConceptDef`: A [lesson about your tab](Learning-helper-lessons) for the game's learning helper. Optional.
* `managerTabConceptOpportunityType`: How important that lesson is: `GoodToKnow`, `Important` or `Critical`. Optional; defaults to `GoodToKnow`, which the learning helper holds back while it already shows several lessons.
* `jobComps`: A list of [`ManagerJobCompProperties`](ManagerJobComp). Like comps in the base game, these add extra features to the feature's jobs. The ones provided by Colony Manager Redux itself are:
  * [`CompProperties_ManagerJobHistory`](HistoryWorker), which records the job's data over time and draws it as a graph.
  * [`CompProperties_DrawOverviewListEntry`](ManagerJobComp#custom-rendering-in-the-overview-and-importexport-tabs), which lets a job change how it's shown in the overview tab.
  * [`CompProperties_DrawExportListEntry`](ManagerJobComp#custom-rendering-in-the-overview-and-importexport-tabs), which lets a job change how it's shown in the import/export tab.
  * `CompProperties_ManagerJobOverview`, which stores the job's manual group in the overview tab. It's added automatically to every `ManagerDef` that has a `managerJobClass`, so don't add it yourself; a `ManagerDef` with two comps of the same class is a config error.

  A job comp can have [default settings](ManagerJobCompDefaultSettings) of its own, shown in the Job Defaults tab with those of your `managerDefaultSettingsClass`.
* `managerComps`: A list of [`ManagerCompProperties`](ManagerComp). Like comps in the base game, these add extra features to the manager itself, the map component that owns a map's jobs and tabs. Some examples from Colony Manager Redux itself are:
  * [`LogsComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerTabs/ManagerTab_Logs.LogsComp.cs), which records job logs.
  * [`LivestockCachesComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerJobs/ManagerJob_Livestock.LivestockCachesComp.cs), which the livestock jobs use to cache various pawn data during game play for performance reasons.

Errors in a `ManagerDef`, such as a class that doesn't derive from the expected base class, are reported as config errors when the game loads.

Players can hide a feature in the mod settings. A hidden feature's tab and settings tab aren't shown, but its jobs keep working.

## Other extension points

* [`RecipeProductResolver`](RecipeProductResolver): if your mod adds recipes whose product isn't a single fixed thing, a resolver tells the Production job what they produce.
* [`AreaFilter`](AreaFilter): hide areas from the manager's area selectors, depending on who the area is for.
* [Learning helper lessons](Learning-helper-lessons): explain your tab to new players through the game's learning helper.
* [Performance settings](Performance-settings): mark your job's coroutines so players can tune how much work they do per tick.
* [AAAA integration](AAAA-integration): let the areas your job uses take part in AAAA's evacuation mode.
* If your mod adds its own grav engine, add `CM_ManagerDatabase` to the engine's `linkableFacilities` (in its `CompProperties_AffectedByFacilities`) so a manager database built on the gravship can carry manager jobs between maps. Colony Manager Redux does this for the vanilla grav engine and Vanilla Gravship Expanded's engines.

## Examples

The best complete examples are the features that come with the mod: their [`ManagerDef`s](../tree/main/Common/Defs/ManagerDefs) and their [code](../tree/main/Source/ColonyManagerRedux.Managers). The foraging feature is one of the smaller ones and a good place to start.
