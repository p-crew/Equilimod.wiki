For now, this page covers the `EquilinoxGuis` class.

***

## `EquilinoxGuis`
A purely static class used to interact with basic notifications.

### Methods
| Name | Arguments | Return type | Description |
| -- | -- | -- | -- |
| `notify` | `String, String, Texture` | `void` | Displays a notification with the given title, text, and texture as an icon. |
| `notify` | `String, String, Texture, function()` | `void` | Displays a notification with the given title, text, and texture as an icon, calling the provided function when the notification is clicked on. |
| `isMenuOpen` | None | `boolean` | Returns `true` if the game menu is open. |
