# Справочник API

Все глобальные таблицы и функции доступны в двух вариантах написания: `snake_case` и `PascalCase` (например, `world.spawn_crate` и `World.SpawnCrate`).

## Глобальные таблицы

| Таблица | Алиас | Назначение |
| :--- | :--- | :--- |
| [`Mod`](mod.md) | `mod` | Метаданные мода, загрузка спрайтов/текстур/звуков/текста, сохранения (`save_data`/`load_data`) |
| [`World`](world.md) | `world` | Спавн пропов, людей, шприцов, управление иерархией, коллбэки столкновений, ПКМ-меню, радиация |
| [`Arsenal`](arsenal.md) | `arsenal` | Спавн огнестрельного, холодного оружия и взрывчатки |
| [`Vehicles`](vehicles.md) | `vehicles` | Спавн и управление машинами (`Karhu`), двигателем, КПП, дверьми и колесами |
| [`Physics`](physics.md) | `physics` | Лучи (`raycast`), перекрытия, силы, сочленения (`Joint2D`), коллайдеры, взрывы (`boom` / `apply_explosion`) |
| [`UI`](ui_graphics.md) | `ui` | Экранный HUD: панели, кнопки, текст, полоски прогресса |
| [`Graphics`](ui_graphics.md) | `graphics` | Линии (`LineRenderer`), мировой текст (`TextMesh`), цвета и слои спрайтов |
| [`Audio`](audio_gore.md) | `audio` | Проигрывание `AudioClip` и звуковых файлов с учетом громкости эффектов |
| [`Gore`](audio_gore.md) | `gore` | Эффекты крови, брызги, лужи, рвота, кровавые взрывы |
| [`Camera`](camera.md) | `camera` | Позиция, ортографический зум, лимиты `RoamCam`, перевод координат `screen_to_world` |
| [`Input`](input.md) | `input` | Клавиатура, кнопки мыши, колесико, экранные и мировые координаты курсора |
| [`Scene`](scene.md) | `scene` | Индекс и имя текущей сцены, загрузка сцен |
| [`Events`](events.md) | `events` | Шина пользовательских событий между скриптами и модами |
| [`Dials`](dials.md) | `dials` | Чтение настроек игры (язык, графика, итерации физики, gore, громкость) |
| [`Time`](time_log.md) | `time` | Дельты, `timeScale`, таймеры (`after` / `every`), номер кадра |
| [`Log`](time_log.md) | `log` | Вывод в консоль Unity (`log`, `log_warning`, `log_error`) |

## Зарегистрированные типы Unity (`UserData`)

MoonSharp открывает прямой доступ к публичным свойствам и методам следующих типов:

- **Базовые:** `Vector2`, `Vector3`, `Color`, `GameObject`, `Transform`, `Component`
- **Физика 2D:** `Rigidbody2D`, `Collider2D`, `BoxCollider2D`, `CircleCollider2D`, `PolygonCollider2D`, `Joint2D`, `AnchoredJoint2D`, `HingeJoint2D`, `DistanceJoint2D`, `SpringJoint2D`, `FixedJoint2D`, `SliderJoint2D`, `WheelJoint2D`
- **Графика и аудио:** `SpriteRenderer`, `Sprite`, `Texture2D`, `LineRenderer`, `TextMesh`, `Camera`, `RoamCam`, `AudioClip`
- **Игровые классы:** `Anatomy`, `Limb`, `Grit`, `Car`, `CarPart`, `Wheel`, `Syringe`, `Serum`

## Основные поля и методы UserData-типов

- `Component` (базовый для `Limb`, `Anatomy`, `Grit`, `Car`, `Rigidbody2D`, `SpriteRenderer` и др.): `c.gameObject`, `c.transform`.
- `GameObject`: `go.name`, `go.tag`, `go.layer`, `go.activeSelf`, `go:SetActive(bool)`.
- `Anatomy`: `blood` (`0..100`), `air` (`0..100`), `pain`, `choke`, `mood` (`0..6`), `ablaze` (`bool`), `fallen` (`bool`), `brainHit` (`bool`), `fightHp`, `walkDir` (`-1/0/1`), `Ignite()`, `Douse()`, `Gib()`, `Pulse()`.
- `Limb`: `kind` (`0..13`), `hp`, `drip`, `wet`, `teeth`, `owner` (`Anatomy`), `body` (`Rigidbody2D`), `sr` (`SpriteRenderer`).
- `Grit`: `tough` (прочность), `metal` (`bool`), `soft` (`bool`).
- `Car`: `running` (`bool`), `gear` (`-1..3`), `automatic` (`bool`), `engineOk` (`bool`), `wrecked` (`bool`), `door` / `hood` / `trunk` (`CarPart`), `Engine(bool)`.

## Масштаб мира (единицы Unity)

- Стандартный ящик: `~0.8–1.0` юнита.
- Рост человека (`Anatomy.Ppu = 27`): `~1.8` юнита.
- Длина автомобиля `Karhu` (`ppu = 32`): `~4.5` юнита.
- В `mod.load_sprite(path, ppu)` по умолчанию `ppu = 20` (спрайт `40x40` пикселей будет `2x2` юнита).
