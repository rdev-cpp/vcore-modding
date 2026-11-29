# Gravity Controller

Toggles zero-gravity with `G`, time dilation with `T`, and persists the gravity state in `storage.json`.

```lua
local zeroG = false

function on_init()
    zeroG = mod.load_data("zero_g", "0") == "1"
    physics.set_gravity(0, zeroG and 0 or -9.81)
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end

    if input.get_key_down("G") then
        zeroG = not zeroG
        physics.set_gravity(0, zeroG and 0 or -9.81)
        mod.save_data("zero_g", zeroG and "1" or "0")
        log("Zero-G: " .. tostring(zeroG))
    end

    if input.get_key_down("T") then
        local slow = time.get_time_scale() < 0.9
        time.set_time_scale(slow and 1.0 or 0.25)
    end
end
```
