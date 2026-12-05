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
world.register_spawn_item(lane, icon_sprite, spawn_callback, en_name, en_info, ru_name, ru_info)
```

- `lane` (`number`): integer `0..5`.
- `icon_sprite` (`Sprite`): square icon sprite (32x32 recommended).
- `spawn_callback` (`function(x, y)`): called on left-click in the world; must return a `GameObject`.

- `en_name`, `en_info` (`string`, optional): English name and description.
- `ru_name`, `ru_info` (`string`, optional): Russian name and description.

The name and description appear when hovering over the item in the Q-menu. A missing or empty English name falls back to the mod name; a missing or empty Russian name falls back to the English name. A missing English description is empty; a missing or empty Russian description falls back to the English description. Pass `nil` to skip an argument before a later one.


## Example

```lua
local crateSprite = nil

function on_init()
    crateSprite = mod.load_sprite("assets/crate.png", 32)
    world.register_spawn_item(0, crateSprite, function(x, y)
        return world.create_prop("my_crate", crateSprite, x, y, 5.0, 0.5, 0.1, 1.0)
    end, "Crate", "A sturdy wooden crate.", "Ящик", "Прочный деревянный ящик.")
end
```

When a mod is disabled in the menu, its registered spawn items are automatically removed.
