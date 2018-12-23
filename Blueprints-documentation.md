This page covers the `BlueprintRegistry` class. Due to the large number of blueprint components, there will be separate documentation pages for different types of component.

***

## `BlueprintRegistry`
This purely static class is used to add new entity blueprints into the game.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `registerBlueprint` | `{}` | `void` | Registers the given blueprint with the game. |

#### Settings object for `registerBlueprint`
The `registerTask` method takes a JavaScript object which **can** have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `id` | `int` | Yes | A unique ID for the blueprint that is used to reference it in Equilinox. |
| `name` | `String` | Yes | The name of the entity that is created by the blueprint. |
| `description` | `String` | Yes | A description of the entity created by the blueprint. |
| `classification` | `String` | Yes | The classification that the entity belongs to. |
| `cost` | `int` | Yes | How many Diversity Points it costs to purchase one of the entity. | 
| `dpRate` | `int` | No | How many Diversity Points the entity generates per minute in-game. |
| `roamingRange` | `int` | No | How far the entity can roam in-game (if it can move around). |
| `placementSound` | `Sound` | No | The sound played when the entity is placed in the world. |
| `water` | `{}` |          