# World (`world`)

Object spawning, hierarchy, people, syringes, right-click context actions, radiation, and collision hooks.

## Spawning & Lifecycle

- `world.create_prop(name, sprite, x, y, mass, friction, bounce, scale)` -> `GameObject`
- `world.create_empty(name, x, y)` -> `GameObject`
- `world.clone(go, x, y)` -> `GameObject | nil`
- `world.destroy(go)`
- `world.find(name)` -> `GameObject | nil`
- `world.find_with_tag(tag)` -> `GameObject[]`
- `world.get_grabbed()` -> `GameObject | nil` — object currently held by the cursor (`Tugger.Gripped`).
- `world.register_spawn_item(lane, sprite, spawn_callback, en_name, en_info, ru_name, ru_info)` — registers an item in the `Q` menu (lanes `0..5`). Names and descriptions are optional; see [SpawnShelf](../shelf.md) for argument order and an example.

## Transform, Hierarchy & Properties

- `world.get_position(go)` -> `{ x, y, z }` / `world.set_position(go, x, y, z)`
- `world.get_rotation(go)` -> `angle` / `world.set_rotation(go, angle)`
- `world.get_scale(go)` -> `{ x, y, z }` / `world.set_scale(go, sx, sy, sz)`
- `world.set_parent(child, parent, world_position_stays)`
- `world.get_parent(child)` -> `GameObject | nil`
- `world.get_children(parent)` -> `{ GameObject, ... }`
- `world.set_active(go, active)` / `world.is_active(go)` -> `boolean`
- `world.get_name(go)` / `world.set_name(go, name)`
- `world.get_tag(go)` / `world.set_tag(go, tag)` — no custom tags are defined in the project; only built-in Unity tags (`"Untagged"`, `"Player"`, `"MainCamera"`, `"Respawn"`, `"Finish"`, `"GameController"`) are valid (undefined tags throw an error).
- `world.get_layer(go)` / `world.set_layer(go, layer)` (`0..31`; named project layers: `0` `Default`, `1` `TransparentFX`, `2` `Ignore Raycast`, `4` `Water`, `5` `UI`). Sorting layers for `set_sorting`: `"Default"`, `"New Layer 1"`.
- `world.get_screen_size()` -> `{ width, height }`
- `world.freeze(go)` / `world.thaw(go)`
- `world.get_grit(go)` / `world.set_grit(go, value)`
- `world.shatter(go)` — shatters the object's sprite into debris (`Shatter.Burst`).

## Base Items & Props

- `world.spawn_person(x, y)`, `world.spawn_crate(x, y)`, `world.spawn_barrel(x, y)`, `world.spawn_pistol(x, y)`, `world.spawn_knife(x, y)`, `world.spawn_car(x, y)`
- Props: `spawn_wood_door`, `spawn_iron_door`, `spawn_lever`, `spawn_chair`, `spawn_sofa`, `spawn_table`, `spawn_melon`, `spawn_brick_wall`, `spawn_wood_wall`, `spawn_rod`, `spawn_bonfire`, `spawn_boombox`, `spawn_tv`, `spawn_soap`, `spawn_rope` (all take `(x, y)`).
- Weapons are also aliased as `world.spawn_*` (see [`Arsenal`](arsenal.md)).

## People & Anatomy

- `world.get_all_people()` -> `{ GameObject, ... }` (`Anatomy.All`).
- `world.get_anatomy(go)` -> `Anatomy | nil`
- `world.get_limb(go)` -> `Limb | nil`
- `world.get_limbs(go)` -> `{ Limb, ... }`
- `world.get_human_vitality(go)` -> `{ blood, air, pain, choke, mood, ablaze, fallen, brain_hit, fight_hp }`
- `world.get_pulse(go)` -> `number`
- `world.damage_human(go, power, cx, cy)`
- `world.wound_limb(go, px, py, dx, dy, power)`
- `world.scar_limb(go, px, py, radius, pit)`
- `world.gib(go)`
- `world.ignite_human(go)` / `world.douse_human(go)`
- `world.heal_human(go)`
- `world.set_human_mood(go, mood)` (`0` Calm .. `6` Gone)
- `world.set_walk_dir(go, dir)` (`-1`, `0`, `1`)

## Syringes & Serums

- `world.spawn_syringe(serum, x, y)` -> `GameObject`
  `serum`: index `0..6` or name (`"nausea"`, `"paralysis"`, `"corrosion"`, `"regeneration"`, `"sleeping"`, `"infection"`, `"lethal"`).
- `world.spawn_tranq(x, y)` -> `GameObject`
- `world.inject_human(go, serum, level)` (`level`: `0..2`)
- `world.create_custom_syringe(x, y, r, g, b, glow, callback)` -> `GameObject`
  Creates a physical syringe with custom liquid color (`r, g, b` in `0..1`) and optional `glow` (`boolean`). On injection calls:
  `callback(personGo, limb, level, syringeGo, tipX, tipY)`.

## Right-Click Context Menu

- `world.add_context_action(go, label, callback)` — adds an entry to the native RMB context menu, calling `callback(go)`. Attach to the root `person` `GameObject` so it appears on every limb.
- `world.clear_context_actions(go)` — removes entries added by the current mod.

## Collision, Trigger & Click Callbacks

- `world.listen_collision(go, function(self, other, speed, x, y))`
- `world.listen_collision_exit(go, function(self, other))`
- `world.listen_trigger(go, function(self, other))`
- `world.listen_trigger_exit(go, function(self, other))`
- `world.listen_click(go, function(self))`

## Radiation & Effects

- `world.add_radiation(x, y, radius, seconds)`
- `world.get_radiation(x, y)` -> `number`
- `world.clear_radiation()`
- `world.nuke_explosion(x, y)` (`Mushroom.Go`)
- `world.boom(x, y, reach, force)` (`Blast.Boom`)
- `world.spawn_tracer(fx, fy, tx, ty)`
- `world.flash(x, y, size, r, g, b, life)`
- `world.burst(x, y, dx, dy, cone, count, speed, r1, g1, b1, r2, g2, b2, pull)`
- `world.burst_blood`, `world.radial_blood`, `world.gore_explosion` — aliases for [`Gore`](audio_gore.md).
