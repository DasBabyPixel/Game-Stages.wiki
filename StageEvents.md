

## event.registerStage
Registers a game stage. Only call once and remember the result to restrict content.
```js
GameStage registerStage(String name)
```

## event.mods
Creates a `Collection` for the given mods. This collection contains all content for the given mods for all types, items, fluids, recipes, etc.

```js
Collection mods(ModContainer... mods)

mods("minecraft")
mods("minecraft", "botania")
```

## event.items
```js
Collection items(ItemsContainer... inputs)
```

## event.restrictItems
```js
ItemsRestrictionEntry restrictItems(RestrictionPredicate predicate, ItemsContainer... items)
```

## event.registerItemStackEntry
```js
ItemStackRestrictionEntry registerItemStackEntry(RestrictionPredicate predicate)
```

## event.restrictItemStacks
```js
ItemStacksRestrictionEntry restrictItemStacks(ItemRestrictionDecider decider, ItemsContainer... items)
```

## event.fluids
```js
Collection fluids(FluidsContainer... inputs)
```

## event.restrictFluids
```js
FluidsRestrictionEntry restrictFluids(RestrictionPredicate predicate, FluidsContainer... fluids)
```

## event.recipes
```js
Collection recipes(RecipesContainer... inputs)
```

## event.restrictRecipes
```js
RecipesRestrictionEntry restrictRecipes(RestrictionPredicate predicate, RecipesContainer... recipes)
```