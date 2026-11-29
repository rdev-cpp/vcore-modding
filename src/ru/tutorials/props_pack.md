# Кастомные пропы и взрывчатка

Пример мода, добавляющего два предмета на полку `0` в `SpawnShelf` (`Q`): тяжелый стальной ящик и TNT-ящик, который взрывается от сильного удара или урона через оригинальный `physics.boom`.

```lua
local steelSprite = nil
local tntSprite = nil

function on_init()
    steelSprite = mod.load_sprite("assets/steel_crate.png", 32)
    tntSprite = mod.load_sprite("assets/tnt_crate.png", 32)

    world.register_spawn_item(0, steelSprite, function(x, y)
        return world.create_prop("steel_crate", steelSprite, x, y, 14.0, 0.45, 0.04, 1.0)
    end)

    world.register_spawn_item(0, tntSprite, function(x, y)
        local go = world.create_prop("tnt_crate", tntSprite, x, y, 4.0, 0.55, 0.12, 1.0)
        local detonated = false

        world.listen_collision(go, function(self, other, speed, cx, cy)
            if detonated or speed < 7.5 then return end
            detonated = true
            local p = world.get_position(self)
            world.shatter(self)
            world.destroy(self)
            physics.boom(p.x, p.y, 4.6, 260.0)
        end)

        return go
    end)
end
```

Использование `world.listen_collision` избавляет от ручной проверки скорости каждого ящика в `on_update`.
