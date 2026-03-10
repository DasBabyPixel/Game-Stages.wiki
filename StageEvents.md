# A few tips to begin

 - Use VSCode with the ProbeJS extension for autocomplete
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
Creates an `ItemCollection` from the given inputs
```js
ItemCollection items(ItemsContainer... inputs)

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
```

## event.fluids
Creates a `FluidCollection` from the given inputs
```js
FluidCollection fluids(FluidsContainer... inputs)

fluids("water")
fluids("minecraft:water")
// A FluidCollection can be used as an input
fluids(fluids("water"))
fluids(fluids(fluids("water")))

fluids("water", "lava")
fluids(fluids("water"), fluids("lava"))
// .-prefix to explicitly reference an fluid. Equivalent to above
fluids(".water", ".lava")

// #-prefix to reference a tag
fluids("#c:gaseous")

// @-prefix to reference a mod
fluids("@minecraft")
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

## event.restrictItems
ItemRestrictionEntry restrictItems(RestrictionPredicate predicate, ItemsContainer... items)
