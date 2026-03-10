# A few tips to begin

# StageEvents.register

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