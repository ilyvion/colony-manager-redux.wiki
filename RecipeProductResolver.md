The Production job needs to know what a recipe produces: its 'Maintain stock' mode counts the product toward the job's target, and linking jobs together matches one job's products to another job's ingredients. For a recipe with a single fixed product (`RecipeDef.ProducedThingDef`), that's simple. For recipes whose product depends on the ingredient, like butchering, cutting stone blocks or smelting, a `RecipeProductResolver` works out what they produce.

If your mod adds recipes like that, you can register a resolver for them, so Production jobs can maintain a stock of their products.

## Registering a resolver

```xml
<ColonyManagerRedux.RecipeProductResolverDef>
    <defName>MyMod_ResolveMyRecipes</defName>
    <order>100</order>
    <resolverClass>My.Custom.RecipeProductResolver_MyRecipes</resolverClass>
</ColonyManagerRedux.RecipeProductResolverDef>
```

For each recipe, resolvers are tried in ascending `order`, and the first one whose `CanResolve` returns `true` is used. `order` defaults to 100. The mod's own resolvers use the default, except the one for recipes with a single fixed product, which uses 1000 so it's tried last. A recipe no resolver can handle isn't offered by the Production job.

## Writing a resolver

```csharp
public sealed class RecipeProductResolver_MyRecipes : RecipeProductResolver
{
    public override bool CanResolve(RecipeDef recipe) =>
        recipe.HasModExtension<MyRecipeExtension>();

    public override void ConfigureFilter(RecipeDef recipe, ThingFilter filter) =>
        filter.SetAllow(MyThingCategoryDefOf.MyProducts, true);
}
```

* `CanResolve(recipe)`: Whether this resolver handles the recipe.
* `ConfigureFilter(recipe, filter)`: Allows in `filter` everything the recipe counts as producing. This is the filter a 'Maintain stock' job counts toward its target. Only called for recipes `CanResolve` returned `true` for.

Optionally, also override:
* `ConfigureLinkableProductFilter(recipe, filter)`: The subset of `ConfigureFilter`'s result that the recipe can actually produce, used when linking jobs. Override it when `ConfigureFilter` is broader than that, for example when it allows a whole thing category that other mods may have added unrelated things to. Defaults to `ConfigureFilter`.
* `IngredientsProducing(recipe, candidateIngredients, desiredOutputs)`: Of the ingredients the recipe accepts, those that can produce at least one of `desiredOutputs`. A job linked to other jobs uses this to restrict its own ingredients to what the jobs it supplies actually need. Defaults to returning every candidate, i.e. no restriction; override it only if the product really can be worked out per ingredient, as it can for butchering.

`RecipeProductResolvers.ResolverFor(recipe)` returns the resolver that applies to a recipe, if you need it from your own code.

The mod's own resolvers are in [`ProductResolvers`](../tree/main/Source/ColonyManagerRedux.Managers/ProductResolvers), and registered in [`RecipeProductResolvers_Core.xml`](../blob/main/Common/Defs/RecipeProductResolverDefs/RecipeProductResolvers_Core.xml).
