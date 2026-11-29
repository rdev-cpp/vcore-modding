# Scene (`scene`)

Active scene info and scene loading. Index `0` is the main menu; indices `>= 1` are game maps.

- `scene.get_active_index()` -> `number`
- `scene.get_active_name()` -> `string`
- `scene.load_by_index(index)`
- `scene.load_by_name(name)`
