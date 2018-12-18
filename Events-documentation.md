This page covers the `Events`, `EventBus`, `GameEvent`, `GameTextLoadEvent`, `ParticleAtlasLoadEvent`, and `BlueprintsLoadEvent` classes.

***

## `EventBus`
This purely static class allows listeners for various game events to be registered with Equilimod.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `on` | `Events, function(<? extends GameEvent>)` | `void` | Registers the provided event listener for the event type given. |

***

## `Events`
This enum contains all of the supported event types. As Equilimod is very early in development, the event system is still quite rough.

### Events
| Name | Event data type | Description |
| -- | -- | -- |
| `PRE_INIT` | `GameEvent` | Runs before the game manager of Equilinox begins initiation. |
| `POST_INIT` | `GameEvent` | Runs after the game manager of Equilinox begins initiation. |
| `PRE_PARTICLE_ATLAS_LOAD` | `ParticleAtlasLoadEvent` | Runs before Equilinox initiates its particle texture atlases. |
| `POST_PARTICLE_ATLAS_LOAD` | `ParticleAtlasLoadEvent` | Runs after Equilinox initiates its particle texture atlases. |
| `PRE_BLUEPRINT_LOAD` | `BlueprintsLoadEvent` | Runs before Equilinox loads all of the animal and plant blueprints. |
| `POST_BLUEPRINT_LOAD` | `BlueprintsLoadEvent` | Runs after Equilinox loads all of the animal and plant blueprints. |
| `PRE_TEXT_INIT` | `GameTextLoadEvent` | Runs before Equilinox loads all of the language data from disk. |
| `POST_TEXT_INIT` | `GameTextLoadEvent` | Runs after Equilinox loads all of the language data from disk. |
| `READY` | `GameEvent` | Runs once the game has loaded and the start screen is shown. |
| `PRE_GAME_UPDATE` | `GameEvent` | Runs before each update tick in-game. |
| `POST_GAME_UPDATE` | `GameEvent` | Runs after each update tick in-game. |

***

## `GameEvent`
The most basic event-data class, from which all other data classes extend.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `getType` | None | `Events` | Returns the type of the event. |

***

## `ParticleAtlasLoadEvent` extends `GameEvent`
The event-data class for Equilinox's particle atlas loading stages.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `getParticleTextures` | None | `Map<Integer, ParticleTexture>` | Returns the internal particle atlas mappings. |

***

## `GameTextLoadEvent` extends `GameEvent`
The event-data class for Equilinox's external text loading stages.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `getGameTexts` | None | `Map<Integer, List<String>>` | Returns the mappings of language Strings used in the game. |

***

## `BlueprintsLoadEvent` extends `GameEvent`
The event-data class for Equilinox's entity blueprint loading stages.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `getBlueprints` | None | `Map<Integer, Blueprint>` | Returns the mappings of entity blueprints in the game. |