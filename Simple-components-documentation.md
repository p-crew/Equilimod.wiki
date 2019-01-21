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
| `time` | `float` | Yes | The average amount of time that it takes for the entity to fully grow (in-game hours). |
| `stages` | `int` | Yes | The number of model stages to use. |
| `subStages` | `int` | No | The number of growth stages between each model change. In order to mark an entity as static, this has to be present (e.g if you want the entity to act as a spreader for a biome). |

***

## `SpreaderComponent`
This component is used to allow non-moving entities to spread a particular biome. The behaviour will not work as expected if the entity has a movement component or any other non-static component.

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

***

## `SoundLooperComponent`
This component allows an entity to emit a constant sound that moves with it.

### Required other components
N/A

### Constructor
The constructor takes a `Sound` and float argument defining the sound that is emitted and the range in which the sound can be heard. For example, `new SoundLooperComponent(SoundRegistry.load("test.wav"), 10)` causes an entity to emit a test sound with a range of 10.

***

## `EquipComponent`
This utility component defines the mounting points for items that an entity picks up. It does not do anything on its own, but is used in conjunction with other components.

### Required other components
N/A

### Constructor
The constructor takes a single array of `Vector3f`s, which define the locations of the mounting points for each model stage the entity has. For example, `new EquipComponent([new Vector3f(1, 0.5, 0.1), new Vector3f(3, 0.75, 0.3)])` defines the mounting points for an entity with two model stages.

***

## `HuntComponent`
This component is used to allow an entity to hunt down other entities and pick up any meat items (classification of `em`).

### Required other components
- `AIComponent`
- `MovementComponent`
- `FightComponent`
- `EquipComponent`

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `range` | `int` | Yes | How far the entity can hunt. |
| `classification` | `String` | Yes | The classification of the entity's prey. |
| `huntYoung` | `boolean` | No | True if the entity hunts young prey. |
| `huntOld` | `boolean` | No | True if the entity hunts old prey. |

***

## `HostileComponent`
This component is used to make an entity hostile towards other entities, attacking them when they get too near.

### Required other components
- `FightComponent`

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `classification` | `String` | Yes | The classification of the entities that can be attacked. |
| `time` | `float` | Yes | The average amount of time between attacks. |
| `notifyPrey` | `boolean` | No | True if the attacked entities should be notified so that they can attempt to flee. |

***

## `FleeComponent`
This component allows an entity to attempt to flee from attackers, and even hide in other entities such as rocks.

### Required other components
- `AIComponent`
- `MovementComponent`

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `safeRange` | `float` | Yes | The target range at which an entity considers itself safe from an attacker.
| `hidingClassification` | `String` | No | The classification of objects that the entity can hide in. |
| `swims` | `boolean` | Yes | True if the entity can swim to flee from attackers. |
| `goesOnLand` | `boolean` | Yes | True if the entity can go on land to flee from attackers. |