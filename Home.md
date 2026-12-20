Welcome to the Colony Manager Redux wiki!

This wiki is for mod authors who want to extend Colony Manager Redux with their own manager features: new manager jobs, new tabs in the manager window, settings, history graphs and so on. Everything the mod itself ships (hunting, forestry, livestock, foraging, resource gathering, power, production, the overview, logs and import/export tabs) is built on the same public API described here, in a separate assembly that has no access to the mod's internals, so anything those features can do, yours can too.

If you just want to use the mod, the [README](https://github.com/ilyvion/colony-manager-redux#readme) and the [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3310027356) are better places to start.

## Pages

* [Adding a custom manager feature](Adding-a-custom-manager-feature): start here. Covers project setup and the `ManagerDef` that ties a feature together.
* Classes you subclass:
  * [`ManagerJob`](ManagerJob): the job itself, which the manager colonist works on.
  * [`ManagerTab`](ManagerTab): the feature's tab in the manager window.
  * [`ManagerSettings`](ManagerSettings): global settings, shown as a tab in the mod settings window.
  * [`ManagerDefaultSettings`](ManagerDefaultSettings): the defaults new jobs start with, shown in the shared Job Defaults tab.
  * [`ManagerJobComp`](ManagerJobComp): comps that add behavior to jobs, including custom rendering in the overview and import/export tabs.
  * [`ManagerJobCompDefaultSettings`](ManagerJobCompDefaultSettings): the defaults a job comp starts with on new jobs, shown in the Job Defaults tab.
  * [`ManagerComp`](ManagerComp): comps that add behavior to the per-map manager.
  * [`HistoryWorker`](HistoryWorker): records the data shown in a job's history graph.
  * [`RecipeProductResolver`](RecipeProductResolver): tells the Production job what a recipe produces.
  * [`AreaFilter`](AreaFilter): hides areas from the manager's area selectors.
* Other topics:
  * [Performance settings](Performance-settings): exposing your coroutines in the mod's performance settings.
  * [AAAA integration](AAAA-integration): letting your job's areas take part in AAAA's evacuation mode.

Questions are welcome on my [Discord server](https://discord.gg/J9Q78avHgM).
