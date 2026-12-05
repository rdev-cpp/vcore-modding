# World (`world`)

Основной модуль для создания и поиска объектов, работы с людьми, шприцами, контекстным меню ПКМ, радиацией и событиями коллизий.

## Создание и жизненный цикл объектов

- `world.create_prop(name, sprite, x, y, mass, friction, bounce, scale)` -> `GameObject`
  Создает физический проп (`SpriteRenderer`, `Rigidbody2D`, `BoxCollider2D`, `Grit`, `Knocker`, `Blotch`).
- `world.create_empty(name, x, y)` -> `GameObject`
  Создает пустой `GameObject` в координатах `(x, y)`.
- `world.clone(go, x, y)` -> `GameObject | nil`
  Дублирует существующий объект в позицию `(x, y)`.
- `world.destroy(go)` — уничтожает объект.
- `world.find(name)` -> `GameObject | nil` — поиск по имени (`GameObject.Find`).
- `world.find_with_tag(tag)` -> `GameObject[]` — поиск по тегу.
- `world.get_grabbed()` -> `GameObject | nil` — возвращает объект, который игрок сейчас держит курсором (`Tugger.Gripped`).
- `world.register_spawn_item(lane, sprite, spawn_callback, en_name, en_info, ru_name, ru_info)` — добавляет предмет в меню `Q` (полки `0..5`). Названия и описания необязательны; порядок аргументов и пример — в разделе [SpawnShelf](../shelf.md).

## Трансформ, иерархия и свойства

- `world.get_position(go)` -> `{ x, y, z }` / `world.set_position(go, x, y, z)`
- `world.get_rotation(go)` -> `angle` / `world.set_rotation(go, angle)` (градусы по оси Z)
- `world.get_scale(go)` -> `{ x, y, z }` / `world.set_scale(go, sx, sy, sz)`
- `world.set_parent(child, parent, world_position_stays)` (`parent` может быть `nil`)
- `world.get_parent(child)` -> `GameObject | nil`
- `world.get_children(parent)` -> `{ GameObject, ... }`
- `world.set_active(go, active)` / `world.is_active(go)` -> `boolean`
- `world.get_name(go)` / `world.set_name(go, name)`
- `world.get_tag(go)` / `world.set_tag(go, tag)` — в проекте нет кастомных тегов, допустимы только встроенные теги Unity (`"Untagged"`, `"Player"`, `"MainCamera"`, `"Respawn"`, `"Finish"`, `"GameController"`); неизвестный тег вызовет ошибку.
- `world.get_layer(go)` / `world.set_layer(go, layer)` (`0..31`; настроенные слои в проекте: `0` `Default`, `1` `TransparentFX`, `2` `Ignore Raycast`, `4` `Water`, `5` `UI`). Sorting layers для `set_sorting`: `"Default"`, `"New Layer 1"`.
- `world.get_screen_size()` -> `{ width, height }`
- `world.freeze(go)` / `world.thaw(go)` — заморозка/разморозка объекта.
- `world.get_grit(go)` / `world.set_grit(go, value)` — чтение/изменение прочности (`Grit.tough`).
- `world.shatter(go)` — разрушение спрайта объекта на физические осколки (`Shatter.Burst`).

## Спавн базовых предметов и пропов

- `world.spawn_person(x, y)` -> `GameObject`
- `world.spawn_crate(x, y)`, `world.spawn_barrel(x, y)`, `world.spawn_pistol(x, y)`, `world.spawn_knife(x, y)`, `world.spawn_car(x, y)`
- Новые пропы: `spawn_wood_door`, `spawn_iron_door`, `spawn_lever`, `spawn_chair`, `spawn_sofa`, `spawn_table`, `spawn_melon`, `spawn_brick_wall`, `spawn_wood_wall`, `spawn_rod`, `spawn_bonfire`, `spawn_boombox`, `spawn_tv`, `spawn_soap`, `spawn_rope` (все принимают `(x, y)` и возвращают `GameObject`).
- Оружие также продублировано в `world.spawn_*` (полный список см. в [`Arsenal`](arsenal.md)).

## Люди и анатомия

- `world.get_all_people()` -> `{ GameObject, ... }` — все персонажи на сцене (`Anatomy.All`).
- `world.get_anatomy(go)` -> `Anatomy | nil`
- `world.get_limb(go)` -> `Limb | nil`
- `world.get_limbs(go)` -> `{ Limb, ... }`
- `world.get_human_vitality(go)` -> `{ blood, air, pain, choke, mood, ablaze, fallen, brain_hit, fight_hp }`
- `world.get_pulse(go)` -> `number` (текущий пульс).
- `world.damage_human(go, power, cx, cy)` — взрывной урон по анатомии.
- `world.wound_limb(go, px, py, dx, dy, power)` — точечное ранение конечности.
- `world.scar_limb(go, px, py, radius, pit)` — след/шрам на конечности.
- `world.gib(go)` — разрыв персонажа на куски.
- `world.ignite_human(go)` / `world.douse_human(go)` — поджечь / потушить.
- `world.heal_human(go)` — полное восстановление крови, дыхания, боли, настроения и HP всех конечностей.
- `world.set_human_mood(go, mood)` — `0` (Calm), `1` (Clutch), `2` (Retch), `3` (Seize), `4` (Limp), `5` (Out), `6` (Gone).
- `world.set_walk_dir(go, dir)` — направление ходьбы (`-1`, `0`, `1`).

## Шприцы и сыворотки

- `world.spawn_syringe(serum, x, y)` -> `GameObject`
  `serum`: число `0..6` или строка (`"nausea"`, `"paralysis"`, `"corrosion"`, `"regeneration"`, `"sleeping"`, `"infection"`, `"lethal"`).
- `world.spawn_tranq(x, y)` -> `GameObject` — спавн транквилизатора.
- `world.inject_human(go, serum, level)` — инъекция сыворотки напрямую (`level`: `0` мало, `1` средне, `2` полностью).
- `world.create_custom_syringe(x, y, r, g, b, glow, callback)` -> `GameObject`
  Создает полноценный физический шприц с кастомным цветом жидкости (`r, g, b` от `0` до `1`) и опциональным свечением `glow` (`boolean`). При введении в человека вызывает:
  `callback(personGo, limb, level, syringeGo, tipX, tipY)`.

## Контекстное меню (ПКМ)

- `world.add_context_action(go, label, callback)`
  Добавляет кнопку с текстом `label` в игровое меню ПКМ. При клике вызывается `callback(go)`.
  Для персонажей привязывайте к корневому `GameObject` человека — тогда кнопка будет видна при ПКМ по любой конечности.
- `world.clear_context_actions(go)` — удаляет пункты, добавленные текущим модом.

## Коллбэки столкновений, триггеров и кликов

- `world.listen_collision(go, function(self, other, speed, x, y))`
- `world.listen_collision_exit(go, function(self, other))`
- `world.listen_trigger(go, function(self, other))`
- `world.listen_trigger_exit(go, function(self, other))`
- `world.listen_click(go, function(self))`

## Радиация и эффекты

- `world.add_radiation(x, y, radius, seconds)` — зона радиации.
- `world.get_radiation(x, y)` -> `number` — уровень радиации в точке.
- `world.clear_radiation()` — удалить все зоны радиации.
- `world.nuke_explosion(x, y)` — ядерный взрыв (`Mushroom.Go`).
- `world.boom(x, y, reach, force)` — оригинальный игровой взрыв (`Blast.Boom`).
- `world.spawn_tracer(fx, fy, tx, ty)` — визуальный трассер пули.
- `world.flash(x, y, size, r, g, b, life)` — вспышка.
- `world.burst(x, y, dx, dy, cone, count, speed, r1, g1, b1, r2, g2, b2, pull)` — выброс искр/осколков.
- `world.burst_blood`, `world.radial_blood`, `world.gore_explosion` — алиасы модуля [`Gore`](audio_gore.md).
