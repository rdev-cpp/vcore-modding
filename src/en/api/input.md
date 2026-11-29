# Input (`input`)

Keyboard and mouse polling. Key names are parsed case-insensitively via `UnityEngine.KeyCode` (`"W"`, `"Space"`, `"F1"`, `"LeftArrow"`, `"LeftShift"`).

- `input.get_key(key)` -> `boolean`
- `input.get_key_down(key)` -> `boolean`
- `input.get_key_up(key)` -> `boolean`
- `input.get_mouse_button(btn)` -> `boolean` (`0` LMB, `1` RMB, `2` MMB)
- `input.get_mouse_button_down(btn)` -> `boolean`
- `input.get_mouse_button_up(btn)` -> `boolean`
- `input.get_mouse_position()` -> `{ x, y }` (screen pixels)
- `input.get_mouse_world()` -> `{ x, y }` (world coordinates via `Camera.main`)
- `input.get_mouse_scroll()` -> `{ x, y }`
