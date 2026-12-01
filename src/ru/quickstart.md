# Быстрый старт

Сделаем мод с прожектором. Он появится по `F5`, будет включаться действием **«Использовать»** и гаснуть при поломке.

## 1. Папка мода

Создайте папку `MyFirstMod` в удобном месте. Добавьте в неё два файла.

## 2. `info.json`

```json
{
  "id": "my_first_mod",
  "name": "My First Mod",
  "version": "1.0.0",
  "author": "YourName",
  "description": "Тестовый прожектор",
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

## 4. Упаковка и проверка

1. [Упакуйте мод и установите `.vcmod`](workshop.md).
2. Откройте карту, включите ночной режим и нажмите `F5`, чтобы создать стул с прожектором под курсором.
3. Возьмите стул и нажмите **«Использовать»** (`F` по умолчанию). Проверьте, что луч переключается, а при поломке появляются частицы.

Сигнатуры методов есть в разделах [Graphics](api/ui_graphics.md) и [Events](api/events.md).
