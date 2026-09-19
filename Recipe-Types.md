## Deep Frying
Deep Frying extends Create's `BasinRecipe`, and has the following properties on top of that:
* `int processingTime` - in ticks since `4.2.4`, in seconds `4.2.3` and earlier
* `FluidIngredient fuel` - the fluid used as fuel. The `amount` is used as a minimum, but only 1/5 is consumed. E.g. if the amount is set to 200mB, a minimum of 200mB is required and 40mB is consumed per process (note that if the minimum is 200mB and e.g. 500mB are provided the consumption rate stays at 40mB)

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

