# Quickstart

Create a spotlight mod. Press `F5` to spawn it, press **Use** to toggle it, and break it to put out the light.

## 1. Mod folder

Create a folder named `MyFirstMod` and add the two files below.

## 2. `info.json`

```json
{
  "id": "my_first_mod",
  "name": "My First Mod",
  "version": "1.0.0",
  "author": "YourName",
  "description": "Test spotlight",
  "dependencies": []
}
```

## 3. `main.lua`

```lua
function on_update(dt)
    if scene.get_active_index() == 0 then return end
    if not input.get_key_down("F5") then return end

    local p = input.get_mouse_world()
    local chair = world.spawn_chair(p.x, p.y)
    local lamp = graphics.create_light(chair, 0.35, 0.35, 8, 1.4, 1, 0.84, 0.5, 65)
    local lit = false
    graphics.set_light_enabled(lamp, lit)

    events.on_activate(chair, function()
        lit = not lit
        graphics.set_light_enabled(lamp, lit)
    end)
    events.on_break(chair, function(_, x, y)
        graphics.set_light_enabled(lamp, false)
        graphics.emit_particles(x, y, 28, 0.55, 3, 0.08, 1, 0.74, 0.28, 1)
    end)
end
```

## 4. Packaging and testing

1. [Package the mod and install the `.vcmod`](workshop.md).
2. Open a map, turn on night mode, and press `F5` to spawn a chair with a spotlight at the cursor.
3. Grab the chair and press **Use** (`F` by default). Check that the beam toggles and particles appear when the chair breaks.

See [Graphics](api/ui_graphics.md) and [Events](api/events.md) for the API signatures.
