# Vehicles (`vehicles`)

Spawning and controlling vehicles (`Car`, `CarPart`, `Wheel`). Control functions accept either the root `GameObject` or any child `CarPart`.

## Functions

- `vehicles.spawn_karhu(x, y)` / `vehicles.spawn(x, y)` -> `GameObject`
- `vehicles.get_car(go)` -> `Car | nil`
- `vehicles.set_engine(go, on)`
- `vehicles.set_gear(go, gear)` (`-1` reverse, `0` neutral, `1..3` forward; disables automatic mode)
- `vehicles.set_automatic(go, auto)`
- `vehicles.toggle_part(go, part_name)` (`"door"`, `"hood"`, `"trunk"`)
- `vehicles.get_state(go)` -> `{ running, gear, automatic, engine_ok, wrecked }`
- `vehicles.puncture_wheel(wheel_go, x, y)`
