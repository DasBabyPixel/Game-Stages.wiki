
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


## event.restrictRecipes
Restrict recipes behind a predicate. Valid inputs for recipes are the same as for `event.recipes`.
Other types in the inputs, like items or fluids, are ignored
```js
RecipesRestrictionEntry restrictRecipes(RestrictionPredicate predicate, RecipesContainer... recipes)

// Restrict oak_planks and spruce_planks, lava is ignored
restrictRecipes(recipes("oak_planks"), "spruce_planks", fluids("lava"))
```

