# Mod (`mod`)

Asset loading, metadata, and per-mod persistent storage. All paths are sandboxed to the mod folder.

## Metadata `mod.info`

Read-only table populated from `info.json`:
- `mod.info.id`
- `mod.info.name`
- `mod.info.version`
- `mod.info.author`
- `mod.info.description`

## Assets

- `mod.load_sprite(path, ppu)` -> `Sprite | nil` (`FilterMode.Point`, default `ppu = 20`)
- `mod.load_texture(path)` -> `Texture2D | nil`
- `mod.load_sound(path)` -> `AudioClip | nil` (`.wav`, `.ogg`, `.mp3`)
- `mod.read_text(path)` -> `string | nil`
- `mod.asset_exists(path)` -> `boolean`
- `mod.get_asset_path(path)` -> `string | nil`

## Persistent Storage (`storage.json`)

Stored in `storage.json` inside the mod folder.

- `mod.save_data(key, value)` — saves string or number value to `storage.json`.
- `mod.load_data(key, default_value)` -> `string` — loads value or returns `default_value` (`""` by default).

```lua
local count = tonumber(mod.load_data("launches", "0")) + 1
mod.save_data("launches", tostring(count))
```
