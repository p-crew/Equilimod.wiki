This page covers the the simple components that can be added to entities using Equilimod.

***

## `GrowthComponent`
This component is used to allow living entities to grow, working its way through all of the models owned by the entity.

### Required other components
N/A

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `dynamic` | `boolean` | Yes | Determines whether the size of the object grows dynamically, or statically (changes size in "blocks"). |
| `time` | `float` | Yes | The average amount of time that it takes for the entity to fully grow (in-game hours). |
| `stages` | `int` | Yes | The number of model stages to use. |
| `subStages` | `int` | If `dynamic` is false | The number of growth stages between each model change. |