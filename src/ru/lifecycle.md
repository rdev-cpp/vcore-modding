# Жизненный цикл мода

`ModManager` запускается до загрузки первой сцены (`BeforeSceneLoad`) и сохраняется между сценами (`DontDestroyOnLoad`).

## Порядок загрузки

1. Сканируются все подпапки в `Mods/`, содержащие `info.json`.
2. Моды сортируются по полю `dependencies`.
3. Для каждого включенного мода создается изолированный `Script` и выполняется `main.lua`.
4. Вызывается `on_init`.

## Хуки (колбэки)

Имена функций можно писать как в `snake_case`, так и в `PascalCase` (например, `on_init` или `OnInit` или `init`).

| Хук | Аргументы | Когда вызывается |
| :--- | :--- | :--- |
| `on_init` | — | Один раз после загрузки `main.lua` |
| `on_update` | `dt` (`number`) | Каждый кадр (`Update`) |
| `on_fixed_update` | `dt` (`number`) | Каждый физический тик (`FixedUpdate`) |
| `on_scene_loaded` | `index` (`number`), `name` (`string`) | При загрузке новой сцены (`index == 0` — главное меню) |
| `on_gui` | — | Во время `OnGUI` (для старого IMGUI; для обычного HUD лучше использовать [`UI`](api/ui_graphics.md)) |
| `on_unload` | — | Перед выгрузкой или отключением мода |

## Работа только на игровых сценах

Так как `on_init` и `on_update` работают и в главном меню (`index == 0`), фильтруйте игровую логику и HUD по сцене:

```lua
function on_scene_loaded(index, name)
    if index == 0 then
        -- мы в главном меню: скрыть HUD, сбросить ссылки на объекты прошлой карты
    else
        -- загрузилась игровая карта
    end
end

function on_update(dt)
    if scene.get_active_index() == 0 then return end
    -- игровая логика
end
```

## Очистка при выгрузке

При отключении мода в меню или вызове `ModManager.ReloadMods()` движок автоматически:
- вызывает `on_unload()`;
- удаляет подписки из `Events`, таймеры из `Time`, колбэки столкновений, пункты контекстного меню и экранный `UI`;
- удаляет предметы мода из `SpawnShelf`;
- уничтожает загруженные модом `Sprite`, `Texture2D` и `AudioClip`.
