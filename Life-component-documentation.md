This page covers the `LifeComponent` class, along with all of the `Death`, `Requirement`, and `EnvironmentFactor` types.

***

## `LifeComponent`
The component required in order for an entity to be alive.

### Constructor
The constructor for `LifeComponent` takes a single JavaScript object with the properties for the component:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `averagePopulation` | `float` | No | The average size of the population of the entity. |
| `averageLifeLength` | `float` | No | The average number of hours that the entity will live for. |
| `defencePoints` | `int` | No | The number of defence points that the entity has. Damage taken is divided by the number of points. |
| `isAnimal` | `boolean` | No | True if the entity is an animal, false otherwise (for plants, etc). |
| `populationFactors` | `float[]` | No | This is somewhat complicated, and for most cases `[0]` should suffice. These factors determine how the population of the entity is counted, with each item in the array stepping up one classification node (`ahl` -> `ah` -> `a`). |
| `death` | `Death` | Yes | The type of death that should occur when the entity dies. |
| `breeding` | `{}` | Yes | The properties regarding how the entity breeds, along with any evolutionary parents. |
| `environment` | `EnvironmentFactor[]` | No | The factors regarding how the environment affects the entity's wellbeing. |

#### Settings object for `breeding`
The `breeding` property takes a JavaScript object which *can* have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `maturityAge` | `float` | Yes | The number of in-game hours before the entity can breed. |
| `averageBreedTime` | `float` | Yes | The average number of in-game hours an entity has to wait after breeding before it can breed again. |
| `parentId` | `int` | No | The ID of the entity type which can evolve to produce this entity. |
| `requiredPoints` | `int` | No | The number of evolution points that are required to evolve this entity from its parent. |
| `secret` | `boolean` | No | True if the species is secret and should be hidden from the evolution tree. |
| `requirements` | `Requirement[]` | No | The requirements that need to be met in order for the entity's parent to be evolved into the entity. |

## Deaths
These types describe what happens when an entity dies.

### `FadeDeath`
Slowly fades away the entity until it disappears.

#### Constructor
The constructor takes a single float argument defining the number of seconds it takes the entity to disappear, e.g. `new FadeDeath(5)` for 5 seconds.

### `FloatDeath`
Causes the entity to turn upside-down and float to the surface of the water. This should only be used for under-water entities. There are no arguments for the constructor.

# TO BE CONTINUED