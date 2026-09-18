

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


## event.restrictFluids
Restrict fluids behind a predicate. Valid inputs for fluids are the same as for `event.fluids`.
Other types in the inputs, like items, are ignored
```js
FluidRestrictionEntry restrictFluids(RestrictionPredicate predicate, FluidsContainer... fluids)

// Restrict water and lava, stone is ignored
restrictFluids(fluids("water"), "lava", items("stone"))
```