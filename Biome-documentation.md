This page covers the `BiomeRegistry` and `BiomeCodes` classes.

***

## `BiomeRegistry`
A static class used to register new biomes with the game.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `registerBiome` | `{}` | `void` | Registers the biome described by the provided JavaScript object. |

#### Settings object for `registerBiome`
The `registerBiome` method takes a JavaScript object which can have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `id` | `String` | Yes | The string ID of the biome, used for referencing it later (e.g. `"VOLCANIC"`). |
| `name` | `String` | Yes | The name of the biome that will be displayed to the user. |
| `colour` | `Colour` | Yes | The colour of the biome. |
| `particleSystem` | `ParticleSystem` | No | The particle system that will spawn particles in the biome. |
| `sound` | `Sound` | No | The sound that will be played when in the biome. |

***

## `BiomeCodes`
A static utility class to get the numeric IDs of vanilla and modded biomes.

### Fields
| Name | Type | Value | Description |
| -- | -- | -- | -- |
| `GRASSLAND` | `int` | `0` | The numeric ID of the grass biome. |
| `FOREST` | `int` | `1` | The numeric ID of the forest biome. |
| `RIVER_BED` | `int` | `2` | The numeric ID of the river bed biome. |
| `DESERT` | `int` | `3` | The numeric ID of the desert biome. |
| `SNOW` | `int` | `4` | The numeric ID of the snow biome. |
| `JUNGLE` | `int` | `5` | The numeric ID of the jungle biome. |
| `SWAMP` | `int` | `6` | The numeric ID of the swamp biome. |
| `LUSH` | `int` | `7` | The numeric ID of the lush biome. |
| `WOODLAND` | `int` | `8` | The numeric ID of the wood biome. |
| `TROPICAL` | `int` | `9` | The numeric ID of the tropical biome. |

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `get` | `String` | `int` | Returns the numeric ID of the biome with the specified String ID (either vanilla or modded). |