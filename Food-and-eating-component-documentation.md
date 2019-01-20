This page covers the `FoodComponent` and `EatingComponent` classes, along with all of the `EatingAI`s, `EatingAnimation`s, and food types.

***

## `FoodComponent`
Allows an entity to act as a food for other entities.

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `pacifyTime` | `float` | No | The amount of time that the food calms aggressive entities for. |
| `foodTypes` | `FoodType[]` (not the enum!) | Yes | The types of food that the entity contains (e.g. fruit, root, etc). |

***

## `EatingComponent`
Allows an entity to eat food and have hunger.

### Constructor
The constructor takes a single JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `maxHunger` | `int` | Yes | The maximum number of food points that the entity can have. |
| `hungerRate` | `float` | Yes | The number of food points that the entity requires per in-game hour. |
| `radius` | `float` | Yes | The radius in which the entity will search for food. |
| `diets` | `DietOption[]` | Yes | The different diets that the entity can have. |
| `ai` | `EatingAI` | Yes | The type of AI that controls eating behaviour. |
| `runs` | `boolean` | No | True if the entity runs towards its food. |
| `eggStage` | `boolean` | No | True if the entity has an initial growth stage in which it is an egg and does not need to eat. |

***

## Food types
The following food types can all be added as part of a food.

### `FruitFood`
Represents a part of food that acts as a fruit, like berries on a berry bush.

#### Required components
- `FruiterComponent`

#### Constructor
The constructor takes a String and an integer defining the name of the fruit and the number of food points that it delivers. For example, `new FruitFood("Berry", 15)` creates a berry fruit part that provides 15 food points.

### `HoneyFood`
Represents a part of food that is eaten like honey from a hive.

#### Required components
- `HiveComponent`

#### Constructor
The constructor takes a String and an integer defining the name of the "honey" and the number of food points that it delivers. For example, `new HoneyFood("Sour honey", 3)` creates a honey fruit part that provides 3 food points.

### `RootVegetableFood`
Represents a root vegetable part of the food that dies once a number of foods have been taken from it.

#### Required components
- `GrowthComponent`

#### Constructor
The constructor takes a single JavaScript object with the following properties (note that a `SpawnDeath` should be used for the food type to function properly):

| Name | Type | Description |
| -- | -- | -- |
| `name` | `String` | The name of the root vegetable part. |
| `foodPoints` | `int` | The number of food points that the root vegetable provides. |
| `death` | `Death` | The type of death that occurs when the food entity dies (for best results, a `SpawnDeath` should be used that spawns some other kind of food, such as a potato or carrot). |

### `SampleFood`
Represents a part of the food that can be "sampled" multiple times, as if the eater is simply tasting it.

#### Required components
N/A

#### Constructor
The constructor takes a String and an integer defining the name of the sample and the number of food points that it delivers. For example, `new SampleFood("Apple bite", 5)` creates a sampled part that provides 5 food points.

### `SharedFood`
Represents a part of a food that can be shared amongst multiple entities.

#### Required components
N/A

#### Constructor
The constructor takes a single JavaScript object with the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `name` | `String` | The name of the food part. |
| `foodPoints` | `int` | The number of food points that the shared food provides. |
| `portions` | `int` | The number of portions that can be taken from the food. If the food has multiple models, they will be cycled through as the portions are consumed. |

### `WholeFood`
Represents a food part that takes up the whole food.

#### Required components
- `GrowthComponent`

#### Constructor
The constructor takes a single JavaScript object with the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `name` | `String` | The name of the food. |
| `foodPoints` | `int` | The number of food points that the food provides. |
| `death` | `Death` | The type of death that occurs when the food is consumed. |

***

## `DietOption`
This class represents a type of diet that an entity can have when feeding from a particular food entity.

### Constructor
The constructor takes a single JavaScript object with the following properties:

| Name | Type | Description |
| -- | -- | -- |
| `classification` | `String` | The classification code for the food entities that this diet applies to. |
| `type` | `FoodType` (the enum!) | The enum value representing the type of food part that this diet applies to. |
| `animation` | `EatingAnimation` | The animation that is carried out when an entity follows this diet. |

***

## `FoodType`
Not to be confused with the food type classes, this is an enum which is used to represent different parts of foods to consume for diets. Each value corresponds to one of the food types.

### Values
- `WHOLE`
- `FRUIT`
- `UPROOT`
- `SAMPLE`
- `TO_SHARE`
- `HONEY`
- `ROOT_VEGETABLE`

***

## Eating animations
The following animations can all be used to configure how an entity carries out its diet. All of the constructors are empty (e.g. `new DiggingAnimation()`, `new DivingAnimation()`, `new ThrowingAnimation()`, etc).

### `DiggingAnimation`
Causes the entity to "dig up" the food.

### `DivingAnimation`
Causes the entity to dive underwater to reach the food, as is done by beavers.

### `InstantEatAnimation`
Causes the entity to simply eat the food, without any special animation.

### `SimpleEatAnimation`
The default eating animation, having the entity rock by the food it is consuming.

### `ThrowingAnimation`
Causes the entity to throw the food into the air, like the rabbit does with carrots.

***

## Eating AIs
The two following AIs are used to define how the entity goes about its eating. Both AIs have empty constructors (e.g. `new StandardEatingAI`).

### `StandardEatingAI`
The AI used for all land entities.

### `FishEatingAI`
The AI used for all fish, allowing them to swim towards their targets unless they have fled.