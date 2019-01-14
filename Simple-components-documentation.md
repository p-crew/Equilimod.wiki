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

***

## `SpreaderComponent`
This component is used to allow non-moving entities to spread a particular biome. The behaviour will not work as expected if the entity has a movement component.

### Required other components
N/A

### Constructor
The constructor takes a single JavaScript object which has the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `biome` | `int` | The ID of the biome that the entity spreads. |
| `strength` | `float` | The strength of the spreading, as a percentage. |
| `range` | `float` | The range in which the entity can spread the biome. |