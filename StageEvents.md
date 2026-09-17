# A few tips to begin

 - Use VSCode with the ProbeJS extension for autocomplete
 - All operations not documented here are considered internal. Sometimes auto-complete will expose some operations, do not use them.
 - Events can be destructured into their own methods using `destructurable`.
This makes code and registration easier and more readable.

```js
StageEvents.register(event => {
    let logs_no_oak = event.items("#minecraft:logs").except(event.items("minecraft:oak_log"))
    let arrows = event.items("#minecraft:arrows")
    let axes = event.items("#minecraft:axes")
    let mc_fluids = event.fluids("@minecraft")
})
```
becomes
```js
StageEvents.register(event => {
    const { items, fluids } = destructurable(event)
    let logs_no_oak = items("#minecraft:logs").except(items("minecraft:oak_log"))
    let arrows = items("#minecraft:arrows")
    let axes = items("#minecraft:axes")
    let mc_fluids = fluids("@minecraft")
})
```
Snippet:
```js
const { 
    mods, 
    items, 
    fluids, 
    recipes, 
    registerStage, 
    restrictItems, 
    restrictFluids, 
    restrictRecipes 
} = destructurable(event)
```


# StageEvents.register

This is the main entrypoint where you are supposed to register stages.

Any operations on the `event` object are only valid within the event call. Storing the event object is not recommended and will result in undefined behavior or crashes. For complex projects it is strongly recommended to write helper functions in your KubeJS scripts.

```js
StageEvents.register(event => {
    const { mods, items, fluids, registerStage, restrictItems, restrictFluids } = destructurable(event);

    console.log("Event: register")

    let stone_age = registerStage("stone_age")
    let iron_age = registerStage("iron_age")
    let i_s = iron_age.and(stone_age)

    let ms = mods("minecraft", "ftbquests")

    let mclogs = items("#minecraft:logs").only(mods("minecraft"))
    restrictItems(stone_age, ms.except(mclogs))
    restrictFluids(iron_age, fluids("@minecraft"))
})
```

## event.registerStage
Registers a game stage. Only call once and remember the result to restrict content.
```js
GameStage registerStage(String name)
```

## event.items
Creates an `Collection` from the given inputs
```js
Collection items(ItemsContainer... inputs)

items("stone_axe")
items("minecraft:stone_axe")
// An ItemCollection can be used as an input
items(items("stone_axe"))
items(items(items("stone_axe")))

items("stone_axe", "stone_shovel")
items(items("stone_axe"), items("stone_shovel"))
items("stone_axe").union(items("stone_shovel")
// .-prefix to explicitly reference an item. Equivalent to above
items(".stone_axe", ".stone_shovel")

// #-prefix to reference a tag
items("#minecraft:logs")

// @-prefix to reference a mod
items("@minecraft")

// NOTE: Other Collection types can be used as an input. The collections will be unioned in this case.
```

## event.fluids
Creates a `Collection` from the given inputs
```js
Collection fluids(FluidsContainer... inputs)

fluids("water")
fluids("minecraft:water")
// A FluidCollection can be used as an input
fluids(fluids("water"))
fluids(fluids(fluids("water")))

fluids("water", "lava")
fluids(fluids("water"), fluids("lava"))
fluids("water").union(fluids("lava")
// .-prefix to explicitly reference an fluid. Equivalent to above
fluids(".water", ".lava")

// #-prefix to reference a tag
fluids("#c:gaseous")

// @-prefix to reference a mod
fluids("@minecraft")

// NOTE: Other Collection types can be used as an input. The collections will be unioned in this case.
```

## event.recipes
```js
Collection recipes(RecipesContainer... inputs)

recipes("oak_planks")
recipes("minecraft:oak_planks")
// A RecipeCollection can be used as an input
recipes(recipes("oak_planks"))
recipes(recipes(recipes("oak_planks")))

recipes("oak_planks", "spruce_planks")
recipes(recipes("oak_planks"), recipes("spruce_planks"))
recipes("oak_planks").union(recipes("spruce_planks")
// .-prefix to explicitly reference a recipe. Equivalent to above
recipes(".oak_planks", ".spruce_planks")

// @-prefix to reference a mod
recipes("@minecraft")
```

## event.mods
Creates a Collection for the given mods.

```js
Collection mods(ModContainer... mods)

mods("minecraft")
mods("minecraft", "botania")
```
The returned Collection will be the same as
```js
items("@" + inputs).union(fluids("@" + inputs))
```

## ItemRestrictionSettings
```js
settings.hiddenName = "builtin:default" // default hidden name
settings.hiddenName = "custom:some_name_function_reference" // function reference to custom name function
settings.hiddenName = null // show name
```

## event.restrictItems
Restrict items behind a predicate. Valid inputs for items are the same as for `event.items`.
Other types in the inputs, like fluids, are ignored.

```js
ItemsRestrictionSettings restrictItems(RestrictionPredicate predicate, ItemsContainer... items)

// Restrict stone and iron_ingot, water is ignored
let entry = restrictItems(items("stone"), "iron_ingot", fluids("water"))

entry.settings() // returns ItemRestrictionSettings
entry.predicate() // returns RestrictionPredicate
entry.items() // returns ItemCollection
```

## event.registerItemStackEntry
Used in combination with `event.restrictItemStacks`.
Creates an `ItemStackRestrictionEntry` used to configure the restriction for a specific item.
```js
ItemStackRestrictionEntry registerItemStackEntry(RestrictionPredicate predicate)

// example
let entry = registerItemStackEntry(stone_age_predicate)
entry.settings() // returns ItemRestrictionSettings
entry.predicate() // returns RestrictionPredicate
```

## event.restrictItemStacks

```js
ItemStacksRestrictionEntry restrictItemStacks(RestrictionDecider decider, ItemsContainer... items)
entry.items() // returns ItemCollection
```


## event.restrictFluids
Restrict fluids behind a predicate. Valid inputs for fluids are the same as for `event.fluids`.
Other types in the inputs, like items, are ignored
```js
FluidRestrictionEntry restrictFluids(RestrictionPredicate predicate, FluidsContainer... fluids)

// Restrict water and lava, stone is ignored
restrictFluids(fluids("water"), "lava", items("stone"))
```

## event.restrictRecipes
Restrict recipes behind a predicate. Valid inputs for recipes are the same as for `event.recipes`.
Other types in the inputs, like items or fluids, are ignored
```js
RecipeRestrictionEntry restrictRecipes(RestrictionPredicate predicate, RecipesContainer... recipes)

// Restrict oak_planks and spruce_planks, lava is ignored
restrictRecipes(recipes("oak_planks"), "spruce_planks", fluids("lava"))
```



# GameStage and RestrictionPredicate
GameStage extends RestrictionPredicate.
A RestrictionPredicate has following operations, allowing composite RestrictionPredicates:
```js
predicate1.and(predicate2) // requires both predicates to be true
predicate1.or(predicate2) // requires at least one predicate to be true
```

# Collections
Collections can contain elements of different types.

```js
// Combines all collections. The returned collection contains all elements
let combined = collection1.union(collection2, ...)

// Filters collection1 to only contain elements in the argument collections
let combined = collection1.only(collection2, ...)

// Filters collection1 to not contain elements in the argument collections
let combined = collection1.except(collection2, ...)
```
