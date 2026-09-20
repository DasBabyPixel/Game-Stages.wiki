# A few tips to begin

 - Use VSCode with the ProbeJS extension for autocomplete
 - All operations not documented here are considered internal. Sometimes auto-complete will expose some operations, do not use them.
 - Events can be destructured into their own methods using `destructurable`.
 - The default `/reload` can be used to reload stages.
 - The in-game command `/stages reload` can be used to reload both KubeJS server-scripts and reload stages without reloading all datapacks.
This makes code and registration easier and more readable.

```js
StageEvents.serverRegister(event => {
    let logs_no_oak = event.items("#minecraft:logs").except(event.items("minecraft:oak_log"))
    let arrows = event.items("#minecraft:arrows")
    let axes = event.items("#minecraft:axes")
    let mc_fluids = event.fluids("@minecraft")
})
```
becomes
```js
StageEvents.serverRegister(event => {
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

# StageEvents.serverRegister

This is the main server entrypoint where you are supposed to register stages.

Any operations on the `event` object are only valid within the event call. Storing the event object is not recommended and will result in undefined behavior or crashes. For complex projects it is strongly recommended to write helper functions in your KubeJS scripts.

```js
StageEvents.serverRegister(event => {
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


# GameStage and RestrictionPredicate
Every GameStage can directly be used as a RestrictionPredicate.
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
