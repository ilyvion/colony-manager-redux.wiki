When making a `ManagerTab`, you have the option to inherit from either `ManagerTab` or `ManagerTab<T> where T : ManagerJob`. The latter mostly just comes with some convenience features for working with tabs that handle a specific job.

I recommend looking at the [`ManagerTab`s](../tree/main/Source/ColonyManagerRedux.Managers/ManagerTabs) from the mod for complete examples of how to make a tab. I will put additional clarifying information on this page at a later time if enough people tell me there's something that's not obvious about the way they work.

If a `ManagerTab` implements `IExposable`, it will be deep-scribed by the mod, so if your tab needs to save data, simply implement `IExposable` for it.