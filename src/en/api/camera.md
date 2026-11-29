# Camera (`camera`)

Main orthographic camera and `RoamCam` limits.

- `camera.get_size()` -> `number` (`orthographicSize`)
- `camera.set_size(size)`
- `camera.get_limits()` -> `{ nearest, farthest }`
- `camera.set_limits(min, max)`
- `camera.get_cruise()` -> `number`
- `camera.set_cruise(speed)`
- `camera.get_position()` -> `{ x, y, z }`
- `camera.set_position(x, y, z)`
- `camera.screen_to_world(screen_x, screen_y)` -> `{ x, y }`
