# Input (`input`)

Чтение клавиатуры и мыши. Названия клавиш парсятся через `UnityEngine.KeyCode` без учета регистра (`"W"`, `"Space"`, `"F1"`, `"LeftArrow"`, `"LeftShift"`).

- `input.get_key(key)` -> `boolean`
- `input.get_key_down(key)` -> `boolean`
- `input.get_key_up(key)` -> `boolean`
- `input.get_mouse_button(btn)` -> `boolean` (`0` ЛКМ, `1` ПКМ, `2` СКМ)
- `input.get_mouse_button_down(btn)` -> `boolean`
- `input.get_mouse_button_up(btn)` -> `boolean`
- `input.get_mouse_position()` -> `{ x, y }` (экранные координаты)
- `input.get_mouse_world()` -> `{ x, y }` (мировые координаты через `Camera.main`)
- `input.get_mouse_scroll()` -> `{ x, y }`
