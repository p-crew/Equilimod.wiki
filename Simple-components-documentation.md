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
| `subStages` | `int` | If `dynamic` is false | The number of growth stages between each model change. In order to mark an entity as static, this has to be present. |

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

***

## `NameComponent`
This component is used to allow entities to have names, which are randomised but can be customised.

### Required other components
N/A

### Constructor
The constructor has no arguments, e.g. `new NameComponent()`.

***

## `SleepComponent`
This component is used to provide living entities with the ability to sleep during specified hours.

### Required other components
- `AIComponent`

### Constructor
The constructor takes a single JavaScript object which has the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `startMin` | `float` | The earliest hour that the entity can begin to sleep. |
| `startMax` | `float` | The latest hour that the entity can begin to sleep. |
| `endMin` | `float` | The earliest hour that the entity can wake up. |
| `endMax` | `float` | The latest hour that the entity can wake up. |

***

## `DropComponent`
This component causes an entity to spawn another entity once it is killed. Unlike the `SpawnDeath` that can be added to living entities, this component is only used when the entity is hunted, e.g. for a drop of meat. 

### Required other components
N/A

### Constructor
The constructor takes a single integer argument defining the ID of the entity that is "dropped" once the entity with the drop component is killed, e.g. `new DropComponent(104)` causes meat to be dropped once hunted.

***

## `SoundComponent`
This component is used to allow an entity to make sounds at random intervals.

### Required other components
- `GrowthComponent`

### Constructor
The constructor takes a single JavaScript object which has the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `time` | `float` | The number of seconds between each sound. |
| `timeVariance` | `float` | The amount of time by which the times between sounds can fluctuate. |
| `sounds` | `SoundEffect[]` | The sound effects that can be made by the entity. |
| `growthStage` | `int` | The minimum growth stage (model number starting from 0) required in order for the entity to have the ability to make sounds. |