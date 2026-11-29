# SpawnShelf (Q-меню)

`SpawnShelf` — панель спавна предметов, которая открывается и закрывается клавишей **`Q`**.

## Вкладки (Lanes)

| Индекс | Содержимое в игре | Доступно для `register_spawn_item` |
| :---: | :--- | :---: |
| `0` | Пользовательская полка (в базе пустая) | Да |
| `1` | Люди | Да |
| `2` | Огнестрел | Да |
| `3` | Ближний бой | Да |
| `4` | Взрывчатка | Да |
| `5` | Пропы и постройки | Да |
| `6` | Машины (`Karhu`) | Нет (зарезервировано движком) |
| `7` | Шприцы и транквилизатор | Нет (зарезервировано движком) |

> **Примечание:** в текущей версии `spawnmenu.cs` забирает модовые предметы только с полок `0..5` (`if (i >= 6) continue;`).

## Регистрация предмета

```lua
world.register_spawn_item(lane, icon_sprite, spawn_callback)
```

- `lane` (`number`): индекс `0..5`.
- `icon_sprite` (`Sprite`): иконка для ячейки меню (обычно 32x32).
- `spawn_callback` (`function(x, y)`): вызывается при клике ЛКМ в мире, должна возвращать `GameObject`.

## Пример

```lua
local crateSprite = nil

function on_init()
    crateSprite = mod.load_sprite("assets/crate.png", 32)
    world.register_spawn_item(0, crateSprite, function(x, y)
        return world.create_prop("my_crate", crateSprite, x, y, 5.0, 0.5, 0.1, 1.0)
    end)
end
```

При отключении мода в меню его предметы автоматически удаляются из `SpawnShelf`.
