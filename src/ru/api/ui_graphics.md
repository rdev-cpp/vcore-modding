# UI и Graphics (`ui`, `graphics`)

## Экранный HUD (`ui`)

Элементы размещаются на отдельном `Canvas` (`1920x1080`, `sortingOrder = 50`). Координаты `(x, y)` задаются **относительно центра экрана**: `(0, 0)` — центр, `(-960, 540)` — левый верхний угол, `(960, -540)` — правый нижний. При выгрузке мода все его UI-элементы удаляются автоматически.

- `ui.create_panel(x, y, w, h, r, g, b, a)` -> `GameObject`
- `ui.create_button(x, y, w, h, text, callback, r, g, b, a)` -> `GameObject`
  Работает без `EventSystem`, подсвечивается при наведении, при клике вызывает `callback(buttonGo)`.
- `ui.create_text(x, y, text, size, r, g, b, a)` -> `GameObject`
- `ui.create_bar(x, y, w, h, value, max_value, r, g, b, a)` -> `GameObject`
- `ui.set_bar(bar_go, value, max_value)` — обновляет заполнение полоски.
- `ui.set_text(go, text)` — меняет текст на `Text` или `Button`.
- `ui.set_position(go, x, y)`
- `ui.set_size(go, w, h)`
- `ui.set_color(go, r, g, b, a)`
- `ui.set_visible(go, visible)`
- `ui.destroy(go)`

## Мировая графика (`graphics` / `world`)

Методы доступны как через `graphics.*`, так и через `world.*`.

- `graphics.create_line(x1, y1, x2, y2, width, r, g, b, a)` -> `GameObject` (`LineRenderer`).
- `graphics.set_line_points(line_go, points_table)`
  Принимает либо массив точек `{ {x=0, y=0}, {x=1, y=2} }`, либо плоский список `{ 0, 0, 1, 2 }`.
- `graphics.create_text(text, x, y, size, r, g, b, a)` -> `GameObject` (`TextMesh` в мировых координатах).
- `graphics.set_text(text_go, text)`
- `graphics.set_sprite_color(go, r, g, b, a)`
- `graphics.set_sorting(go, order, layer_name)`

## Спрайты, шлейфы и частицы

- `graphics.create_sprite(sprite, x, y)` → `GameObject` — Создаёт спрайт в мировых координатах.
- `graphics.set_sprite(go, sprite)` — Меняет спрайт у `SpriteRenderer`. Передайте `nil`, чтобы убрать изображение.
- `graphics.set_sprite_flip(go, horizontal, vertical)` — Отражает спрайт по указанным осям.
- `graphics.set_visible(go, visible)` — Переключает рендереры на самом объекте. Физика продолжает работать.
- `graphics.create_trail(target, lifetime, start_width, end_width, r, g, b, a)` → `GameObject` — Прикрепляет затухающий шлейф. Время жизни в секундах.
- `graphics.set_trail_emitting(trail, enabled)` — Включает или выключает появление новых сегментов.
- `graphics.emit_particles(x, y, count, lifetime, speed, size, r, g, b, a)` — Выпускает до 256 частиц за вызов. Время жизни в секундах.

## Ночное освещение

- `graphics.create_light(target, offset_x, offset_y, radius, intensity, r, g, b, angle)` → `GameObject` — Прикрепляет источник света по локальному смещению.
- `graphics.set_light(light, radius, intensity, r, g, b, angle)` — Меняет параметры источника света.
- `graphics.set_light_enabled(light, enabled)` — Включает или выключает источник света.

Свет виден в ночном режиме. Радиус задаётся в мировых единицах, угол в градусах. При `360` свет круговой, при меньшем угле луч направлен вдоль локальной оси `+X` источника. Спрайты, шлейфы и источники света, созданные этими методами, удаляются при выгрузке мода.
