# Быстрый старт

Создадим минимальный мод, который спавнит кастомный взрывающийся ящик по клавише `F5` или через меню `Q`.

## 1. Папка мода

Откройте папку `Mods/` в корне игры (кнопка **«папка модов»** в меню игры -> *моды*) и создайте внутри каталог `MyFirstMod`.

## 2. Манифест `info.json`

Создайте `Mods/MyFirstMod/info.json`:

```json
{
  "id": "my_first_mod",
  "name": "My First Mod",
  "version": "1.0.0",
  "author": "YourName",
  "description": "Тестовый мод",
  "dependencies": []
}
```

## 3. Скрипт `main.lua`

Создайте `Mods/MyFirstMod/main.lua`:

```lua
function on_init()
    log("Мод загружен!")
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end

    if input.get_key_down("F5") then
        local p = input.get_mouse_world()
        local box = world.spawn_crate(p.x, p.y)
        world.add_context_action(box, "Взорвать", function(target)
            local pos = world.get_position(target)
            world.shatter(target)
            world.destroy(target)
            physics.boom(pos.x, pos.y, 4.6, 260.0)
        end)
    end
end
```

## 4. Запуск

1. Запустите игру (или нажмите **«обновить»** в меню *моды*).
2. Убедитесь, что мод включен (`вкл`).
3. Загрузите любую карту, наведите курсор и нажмите `F5`. При клике ПКМ по ящику появится пункт **«Взорвать»**.
