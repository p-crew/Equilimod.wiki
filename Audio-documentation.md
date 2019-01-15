This page covers the `SoundRegistry` and `SoundEffect` classes.

***

## `SoundRegistry`
This purely static class is used to load sounds and register new music with the game.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `load` | `String` | `Sound` | Loads the sound file with the specified name from the mod's assets folder. |
| `play` | `Sound` | `void` | Plays the given sound in-game. |
| `registerMusic` | `{}` | `void` | Registers a new music track with the game, that can be played using the in-game music player. |

#### Settings object for `registerMusic`
The `registerMusic` method takes a JavaScript object which **can** have the following properties:

| Name | Type | Required? | Description |
| -- | -- | -- | -- |
| `id` | `int` | Yes | The numeric ID that Equilinox will use internally to track the piece of music. |
| `name` | `String` | Yes | The name of the track that will be displayed to the user. |
| `music` | `Sound` | Yes | The actual sound that will be played for the music (obtained using `load(...)`). |
| `locked` | `boolean` | No | True if the piece should be locked initially. |

***

## `SoundEffect`
This class represents a small sound effect that can be played in-game.

### Constructor
The constructor takes three arguments: a `Sound` object, a float defining the range of the sound, and a boolean stating whether the sound loops. For example: `new SoundEffect(SoundRegistry.load("test.wav"), 10, false)`.