# Lifecycle

`ModManager` boots before the first scene loads (`BeforeSceneLoad`) and persists across scene changes (`DontDestroyOnLoad`).

## Boot Sequence

1. Scans `Mods/` subfolders containing `info.json`.
2. Topologically sorts mods by `dependencies`.
3. Creates an isolated `Script` for each enabled mod and executes `main.lua`.
4. Calls `on_init`.

## Hooks

Both `snake_case` and `PascalCase` names are supported (e.g. `on_init`, `OnInit`, `init`).

| Hook | Arguments | When called |
| :--- | :--- | :--- |
| `on_init` | — | Once after `main.lua` executes |
| `on_update` | `dt` (`number`) | Every frame (`Update`) |
| `on_fixed_update` | `dt` (`number`) | Every physics step (`FixedUpdate`) |
| `on_scene_loaded` | `index` (`number`), `name` (`string`) | When a scene loads (`index == 0` is main menu) |
| `on_gui` | — | During `OnGUI` (legacy IMGUI; use [`UI`](api/ui_graphics.md) for HUDs) |
| `on_unload` | — | Before unloading or disabling the mod |

## Running Only on Game Scenes

`on_init` and `on_update` also run in the main menu (`index == 0`). Guard gameplay logic and HUD visibility by scene index:

```lua
function on_scene_loaded(index, name)
    if index == 0 then
        -- main menu: hide HUD and clear stale scene references
    else
        -- game map loaded
    end
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end
    -- gameplay logic
end
```

## Automatic Cleanup

When a mod is disabled or reloaded, the engine automatically:
- invokes `on_unload()`;
- unregisters `Events` listeners, `Time` timers, collision/trigger/click hooks, context menu actions, and `UI` elements;
- removes the mod's items from `SpawnShelf`;
- destroys loaded `Sprite`, `Texture2D`, and `AudioClip` assets.
