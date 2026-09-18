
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
