The core of adding a new feature to Colony Manager Redux is the `ManagerDef`:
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
    <jobComps>
        <li Class="ColonyManagerRedux.CompProperties_ManagerJobHistory">
            <workerClass>My.Custom.ManagerJobHistory</workerClass>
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

These fields are as follows:
* `label`: Used in various places to show the feature's name. Should be in lower-case; gets capitalized as required by the mod.
* `order`: This number is used to decide in which order the manager icons show up in the manager tab window. As a convention, the Colony Manager Redux mod has given each of its manager features a value divisible by 100, except for the logs feature, which uses a value of 5. If you want your feature to show up a specific spot in the list, set this to a number between the two features you want. Otherwise, you can really pick any number.
* `iconPath`: The path to the texture used to represent your manager tab/job visually in the various parts of the manager tab window.
* `iconArea`: Can be one of `Left`, `Middle` and `Right`. This value is optional and defaults to `Middle` when left out. The manager tab window is divided into those three sections; the left and right areas are meant for "specialty" tabs, while "regular" job tabs are intended to go in the middle.
* `managerJobClass`: This sets the [`ManagerJob`](ManagerJob) class associated with your manager feature. This field is optional, as not all manager features need to have associated jobs. Examples of features from the Colony Manager Redux mod without this class set are the overview tab and the logs tab.
* `managerSettingsClass`: This sets the [`ManagerSettings`](ManagerSettings) class associated with your manager feature. This field is optional. These classes are used to render a top-level settings tab in the Colony Manager Redux mod settings window, so if you'd like to place your own genuinely global settings there, you can use this field. It's up to you whether you want to put your settings in your own mod settings or use this feature.
* `managerDefaultSettingsClass`: This sets the [`ManagerDefaultSettings`](ManagerDefaultSettings) class associated with your manager feature. This field is optional. Use it for the default values a newly created job of your feature should start with (target counts, culling behavior, thresholds, etc.); these are rendered in the shared "Job Defaults" tab rather than getting a tab of their own.
* `managerTabClass`: This sets the [`ManagerTab`](ManagerTab) class associated with your manager feature. Unlike the other classes, this one is required. This class is responsible for everything related to the manager tab that is shown in the manager tab window.
* `jobComps`: A list of [`ManagerJobCompProperties`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerJobCompProperties.cs). Like comps from the main game, these can be used to add extra features to manager jobs. The ones provided by the Colony Manager Redux itself are:
  * [`CompProperties_ManagerJobHistory`](../blob/main/Source/ColonyManagerRedux/Comps/CompManagerJobHistory.cs), which is responsible for recording historical job data over time.
  * [`CompProperties_DrawOverviewListEntry`](../blob/main/Source/ColonyManagerRedux/Comps/CompDrawOverviewListEntry.cs), which lets a job override how it gets rendered in the overview tab.
  * [`CompProperties_DrawExportListEntry`](../blob/main/Source/ColonyManagerRedux/Comps/CompDrawExportListEntry.cs), which lets a job override how it gets rendered in the export tab and import dialog.
* `managerComps`: A list of [`ManagerCompProperties`](../blob/main/Source/ColonyManagerRedux/Comps/ManagerCompProperties.cs). Like comps from the main game, these can be used to add extra features to the manager itself. These participate in many of the abilities of the `Manager` map component. Some examples from Colony Manager Redux itself are:
  * [`LogsComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerTabs/ManagerTab_Logs.LogsComp.cs), which is responsible for recording job logs.
  * [`LivestockCachesComp`](../blob/main/Source/ColonyManagerRedux.Managers/ManagerJobs/ManagerJob_Livestock.LivestockCachesComp.cs), which is used by the livestock jobs to cache various pawn data during game play for performance reasons.