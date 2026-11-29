# UI & Graphics (`ui`, `graphics`)

## Screen-Space HUD (`ui`)

Elements live on a `1920x1080` overlay `Canvas` (`sortingOrder = 50`). Coordinates `(x, y)` are **relative to screen center**: `(0, 0)` is center, `(-960, 540)` is top-left, `(960, -540)` is bottom-right. All elements created by a mod are destroyed automatically on unload.

- `ui.create_panel(x, y, w, h, r, g, b, a)` -> `GameObject`
- `ui.create_button(x, y, w, h, text, callback, r, g, b, a)` -> `GameObject` (works without `EventSystem`, highlights on hover, calls `callback(buttonGo)` on click)
- `ui.create_text(x, y, text, size, r, g, b, a)` -> `GameObject`
- `ui.create_bar(x, y, w, h, value, max_value, r, g, b, a)` -> `GameObject`
- `ui.set_bar(bar_go, value, max_value)`
- `ui.set_text(go, text)`
- `ui.set_position(go, x, y)`
- `ui.set_size(go, w, h)`
- `ui.set_color(go, r, g, b, a)`
- `ui.set_visible(go, visible)`
- `ui.destroy(go)`

## World-Space Graphics (`graphics` / `world`)

Available under both `graphics.*` and `world.*`.

- `graphics.create_line(x1, y1, x2, y2, width, r, g, b, a)` -> `GameObject` (`LineRenderer`)
- `graphics.set_line_points(line_go, points_table)` (`{ {x=0, y=0}, {x=1, y=2} }` or `{ 0, 0, 1, 2 }`)
- `graphics.create_text(text, x, y, size, r, g, b, a)` -> `GameObject` (`TextMesh`)
- `graphics.set_text(text_go, text)`
- `graphics.set_sprite_color(go, r, g, b, a)`
- `graphics.set_sorting(go, order, layer_name)`
