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

## Sprites, Trails, and Particles

- `graphics.create_sprite(sprite, x, y)` → `GameObject` — Creates a sprite at world coordinates.
- `graphics.set_sprite(go, sprite)` — Replaces the `SpriteRenderer` sprite. Pass `nil` to clear it.
- `graphics.set_sprite_flip(go, horizontal, vertical)` — Flips the sprite on the selected axes.
- `graphics.set_visible(go, visible)` — Toggles renderers on the object itself. Physics remains active.
- `graphics.create_trail(target, lifetime, start_width, end_width, r, g, b, a)` → `GameObject` — Attaches a fading trail. Lifetime is in seconds.
- `graphics.set_trail_emitting(trail, enabled)` — Starts or stops adding new trail segments.
- `graphics.emit_particles(x, y, count, lifetime, speed, size, r, g, b, a)` — Emits up to 256 particles per call. Lifetime is in seconds.

## Night Lighting

- `graphics.create_light(target, offset_x, offset_y, radius, intensity, r, g, b, angle)` → `GameObject` — Attaches a light at a local offset.
- `graphics.set_light(light, radius, intensity, r, g, b, angle)` — Updates the light settings.
- `graphics.set_light_enabled(light, enabled)` — Enables or disables the light.

Lights are visible in night mode. Radius is in world units and angle is in degrees. Use `360` for a circular light or a smaller angle for a beam along the light's local `+X` axis. Sprites, trails, and lights created with these methods are removed when the mod unloads.
