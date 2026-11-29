# Camera (`camera`)

Управление основной ортографической камерой и лимитами `RoamCam`.

- `camera.get_size()` -> `number` (`orthographicSize`)
- `camera.set_size(size)`
- `camera.get_limits()` -> `{ nearest, farthest }`
- `camera.set_limits(min, max)`
- `camera.get_cruise()` -> `number` (скорость перемещения)
- `camera.set_cruise(speed)`
- `camera.get_position()` -> `{ x, y, z }`
- `camera.set_position(x, y, z)`
- `camera.screen_to_world(screen_x, screen_y)` -> `{ x, y }`
