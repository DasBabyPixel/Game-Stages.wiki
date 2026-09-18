
## event.items
Creates a `Collection` from the given inputs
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
ItemsRestrictionEntry restrictItems(RestrictionPredicate predicate, ItemsContainer... items)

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
ItemStacksRestrictionEntry restrictItemStacks(ItemRestrictionDecider decider, ItemsContainer... items)
entry.items() // returns ItemCollection
```

# ItemRestrictionDecider
Used to declare under which conditions an item should be restricted. 
Allows for ItemStack-specific restrictions, instead of only Item-specific.
`ItemStackRestrictionEntry` instances are acquired from `registerItemStackEntry(RestrictionPredicate)`
An `ItemStackRestrictionEntry` can be directly used as an `ItemRestrictionDecider`.

General Syntax:
```js
{
  type: "<some-type>",
  <type-specific content>
}
```

## predicate
Tests the item for a predicate, if evaluated to true then return the configured restriction, return no restriction if false.
More information on [ItemPredicate](https://minecraft.wiki/w/Predicate?oldid=2690766) at minecraft.wiki
```js
{
  type: "predicate",
  condition: <ItemPredicate>,
  return: <ItemStackRestrictionEntry>
}
```

## sequential
Evaluates the configured `ItemRestrictionDecider`s in order, returns the first restriction it finds. If no restriction is found from the deciders in the `values` tag, then the restriction from `else` is returned. `else` is optional.
```js
{
  type: "sequential",
  values: [
    <ItemRestrictionDecider>,
    <ItemRestrictionDecider>,
    ...
  ],
  else: <ItemStackRestrictionEntry>
}
```

# Examples
```js
let stone_age_entry = registerItemStackEntry(stone_age)
let i_s_entry = registerItemStackEntry(iron_age.and(stone_age))
restrictItemStacks({
    type: "predicate",
    condition: {
    },
    return: stone_age_entry
}, "oak_log")
restrictItemStacks({
    type: "sequential",
    values: [
        {
            type: "predicate",
            condition: {
                items: "#logs"
            },
            return: i_s_entry
        }
    ],
    else: stone_age_entry
}, ".minecraft:stick")
restrictItemStacks({
    type: "sequential",
    values: [
        {
            type: "predicate",
            condition: {
                items: "#logs"
            },
            return: i_s_entry
        }
    ],
    else: stone_age_entry
}, items("@minecraft").except(items("oak_log")))
```