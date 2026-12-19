## Deep Frying
Deep Frying extends Create's `BasinRecipe`, and has the following properties on top of that:
* `int processingTime` - in ticks since `4.2.4`, in seconds `4.2.3` and earlier,
* `FluidIngredient fuel` - the fluid used as fuel. The `amount` is used as a minimum, but only a fifth(20%) is consumed. E.g. if the amount is set to 200mB, a minimum of 200mB is required and 40mB is consumed per process (note that if for more than 200mB is provided, the consumption rate stays at 40mB)

**Example recipe:**

```
{
  "type": "arproddelight:deep_frying",
  "processingTime": 60,
  "heatRequirement": "heated",
  "ingredients": [
    {
      "item": "arproddelight:cut_potatoes"
    }
  ],
  "fuel": {
    "fluidTag": "forge:plantoil",
    "amount": 200
  },
  "results": [
    {
      "item": "arproddelight:fried_cut_potatoes",
      "count": 1
    }
  ]
}
```

## Tonir Cooking
Tonir Cooking has the following properties:
- `Ingredient input` - the input ingredient,
- `ItemStack result` - the resulting item stack,
- `int cookTime` - the cooking time,
- `int xp` - the rewarded XP

**Example recipe:**

```
{
  "type": "arproddelight:tonir_cooking",
  "ingredient": {
    "tag": "forge:dough/wheat"
  },
  "result": {
    "item": "arproddelight:lavash", "count": 1
  },
  "cookTime": 150,
  "xp" : 10
}
```