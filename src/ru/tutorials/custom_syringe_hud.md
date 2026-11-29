# Кастомный шприц и HUD

Пример мода, который:
1. Показывает HUD-кнопку только на игровых сценах (`index > 0`).
2. По клику на кнопку спавнит светящийся кастомный шприц, подбрасывающий человека при инъекции.
3. Добавляет всем людям на карте пункт *«Вылечить»* в меню ПКМ.

```lua
local btn = nil
local knownPeople = {}

local function set_ui(visible)
    if btn ~= nil then ui.set_visible(btn, visible) end
end

function on_init()
    btn = ui.create_button(740, 440, 320, 48, "Spawn Jump Syringe", function()
        local cam = camera.get_position()
        world.create_custom_syringe(cam.x, cam.y + 1.0, 0.72, 0.18, 1.0, true, function(person, limb, level, syr, tx, ty)
            if person == nil then return end
            local limbs = world.get_limbs(person)
            for _, l in ipairs(limbs) do
                local m = physics.get_mass(l.gameObject)
                physics.add_force(l.gameObject, 0, m * 4.5 * (level + 1), 1)
            end
            world.flash(tx, ty, 1.2, 0.72, 0.18, 1.0, 0.35)
        end)
    end, 0.18, 0.18, 0.24, 0.92)

    set_ui(scene.get_active_index() > 0)
end

function on_scene_loaded(index, name)
    knownPeople = {}
    set_ui(index > 0)
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end

    for _, person in ipairs(world.get_all_people()) do
        if knownPeople[person] == nil then
            knownPeople[person] = true
            local pRef = person
            world.add_context_action(pRef, "Вылечить (Mod)", function()
                world.heal_human(pRef)
            end)
        end
    end
end
```
