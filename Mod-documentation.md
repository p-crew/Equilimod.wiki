This page covers the `ModRegistry` and `Mod` classes.

***

## `ModRegistry`
A purely static class that should be used only to register mods with Equilimod.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `registerMod` | `Mod` | `void` | Registers the given mod with the internal system, allowing the mod to work. |
| `getMods` | None | `Map<String, Mod>` | Returns a map of all of the registered mods - it is not recommended to use this. |

***

## `Mod`
Represents a mod in Equilimod, being able to be registered with the system.

# TO BE CONTINUED