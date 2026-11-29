# SpawnShelf (Q-Menu)

`SpawnShelf` is the in-game spawn menu toggled with **`Q`**.

## Lanes

| Index | Base Game Contents | Available for `register_spawn_item` |
| :---: | :--- | :---: |
| `0` | Custom lane (empty by default) | Yes |
| `1` | People | Yes |
| `2` | Firearms | Yes |
| `3` | Melee | Yes |
| `4` | Explosives | Yes |
| `5` | Props & Buildings | Yes |
| `6` | Vehicles (`Karhu`) | No (engine-reserved) |
| `7` | Syringes & Tranq | No (engine-reserved) |

> **Note:** `spawnmenu.cs` currently pulls mod items from lanes `0..5` only (`if (i >= 6) continue;`).

## Registering an Item

```lua
world.register_spawn_item(lane, icon_sprite, spawn_callback)
```

- `lane` (`number`): integer `0..5`.
- `icon_sprite` (`Sprite`): square icon sprite (32x32 recommended).
- `spawn_callback` (`function(x, y)`): called on left-click in the world; must return a `GameObject`.

## Example

```lua
local crateSprite = nil

function on_init()
    crateSprite = mod.load_sprite("assets/crate.png", 32)
    world.register_spawn_item(0, crateSprite, function(x, y)
        return world.create_prop("my_crate", crateSprite, x, y, 5.0, 0.5, 0.1, 1.0)
    end)
end
```

When a mod is disabled in the menu, its registered spawn items are automatically removed.
