# API Reference

All global tables and methods are exposed in both `snake_case` and `PascalCase` (e.g., `world.spawn_crate` and `World.SpawnCrate`).

## Global Tables

| Table | Alias | Purpose |
| :--- | :--- | :--- |
| [`Mod`](mod.md) | `mod` | Mod metadata, asset loading, persistent storage (`save_data`/`load_data`) |
| [`World`](world.md) | `world` | Props, people, syringes, hierarchy, collision/trigger/click hooks, RMB context menu, radiation |
| [`Arsenal`](arsenal.md) | `arsenal` | Firearms, melee weapons, and explosives |
| [`Vehicles`](vehicles.md) | `vehicles` | Spawning and controlling `Karhu` cars, engine, gearbox, doors, wheels |
| [`Physics`](physics.md) | `physics` | Raycasts, overlaps, forces, 2D joints, colliders, explosions (`boom` / `apply_explosion`) |
| [`UI`](ui_graphics.md) | `ui` | Screen-space HUD: panels, buttons, text, progress bars |
| [`Graphics`](ui_graphics.md) | `graphics` | World-space `LineRenderer`, `TextMesh`, sprite color and sorting |
| [`Audio`](audio_gore.md) | `audio` | Playing `AudioClip` and audio files scaled by SFX volume |
| [`Gore`](audio_gore.md) | `gore` | Blood bursts, pools, vomit, smears, gore explosions |
| [`Camera`](camera.md) | `camera` | Position, orthographic zoom, `RoamCam` limits, `screen_to_world` |
| [`Input`](input.md) | `input` | Keyboard, mouse buttons, scroll wheel, screen and world cursor position |
| [`Scene`](scene.md) | `scene` | Active scene index/name, scene loading |
| [`Events`](events.md) | `events` | Custom event bus for intra-mod and cross-mod messaging |
| [`Dials`](dials.md) | `dials` | Read-only game settings (language, graphics, physics iterations, gore, volumes) |
| [`Time`](time_log.md) | `time` | Deltas, `timeScale`, timers (`after` / `every`), frame count |
| [`Log`](time_log.md) | `log` | Unity console logging (`log`, `log_warning`, `log_error`) |

## Registered Unity Types (`UserData`)

MoonSharp exposes public properties and methods of:

- **Core:** `Vector2`, `Vector3`, `Color`, `GameObject`, `Transform`, `Component`
- **2D Physics:** `Rigidbody2D`, `Collider2D`, `BoxCollider2D`, `CircleCollider2D`, `PolygonCollider2D`, `Joint2D`, `AnchoredJoint2D`, `HingeJoint2D`, `DistanceJoint2D`, `SpringJoint2D`, `FixedJoint2D`, `SliderJoint2D`, `WheelJoint2D`
- **Rendering & Audio:** `SpriteRenderer`, `Sprite`, `Texture2D`, `LineRenderer`, `TextMesh`, `Camera`, `RoamCam`, `AudioClip`
- **Game Classes:** `Anatomy`, `Limb`, `Grit`, `Car`, `CarPart`, `Wheel`, `Syringe`, `Serum`

## Key Properties & Methods on UserData Types

- `Component` (base for `Limb`, `Anatomy`, `Grit`, `Car`, `Rigidbody2D`, `SpriteRenderer`, etc.): `c.gameObject`, `c.transform`.
- `GameObject`: `go.name`, `go.tag`, `go.layer`, `go.activeSelf`, `go:SetActive(bool)`.
- `Anatomy`: `blood` (`0..100`), `air` (`0..100`), `pain`, `choke`, `mood` (`0..6`), `ablaze` (`bool`), `fallen` (`bool`), `brainHit` (`bool`), `fightHp`, `walkDir` (`-1/0/1`), `Ignite()`, `Douse()`, `Gib()`, `Pulse()`.
- `Limb`: `kind` (`0..13`), `hp`, `drip`, `wet`, `teeth`, `owner` (`Anatomy`), `body` (`Rigidbody2D`), `sr` (`SpriteRenderer`).
- `Grit`: `tough`, `metal` (`bool`), `soft` (`bool`).
- `Car`: `running` (`bool`), `gear` (`-1..3`), `automatic` (`bool`), `engineOk` (`bool`), `wrecked` (`bool`), `door` / `hood` / `trunk` (`CarPart`), `Engine(bool)`.

## World Scale (Unity Units)

- Standard crate: `~0.8–1.0` units.
- Person height (`Anatomy.Ppu = 27`): `~1.8` units.
- `Karhu` car length (`ppu = 32`): `~4.5` units.
- `mod.load_sprite(path, ppu)` defaults to `ppu = 20` (a `40x40` px sprite becomes `2x2` units).
