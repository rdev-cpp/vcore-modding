# Quickstart

Create a minimal mod that spawns a crate on `F5` with a right-click **Explode** action.

## 1. Mod folder

Open `Mods/` (via **mods -> open folder** in the main menu) and create `Mods/MyFirstMod`.

## 2. Manifest `info.json`

Create `Mods/MyFirstMod/info.json`:

```json
{
  "id": "my_first_mod",
  "name": "My First Mod",
  "version": "1.0.0",
  "author": "YourName",
  "description": "Test mod",
  "dependencies": []
}
```

## 3. Script `main.lua`

Create `Mods/MyFirstMod/main.lua`:

```lua
function on_init()
    log("Mod loaded!")
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end

    if input.get_key_down("F5") then
        local p = input.get_mouse_world()
        local box = world.spawn_crate(p.x, p.y)
        world.add_context_action(box, "Explode", function(target)
            local pos = world.get_position(target)
            world.shatter(target)
            world.destroy(target)
            physics.boom(pos.x, pos.y, 4.6, 260.0)
        end)
    end
end
```

## 4. Test

1. Start the game (or click **reload** in the *mods* menu).
2. Load any map, press `F5` to spawn a crate, then right-click it to trigger **Explode**.
