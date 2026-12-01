# Events (`events`)

Custom event bus for intra-mod or cross-mod communication.

- `events.subscribe(event_name, callback)`
- `events.unsubscribe(event_name, callback)`
- `events.fire(event_name, arg)`

All listeners belonging to a mod are automatically removed on unload.

## Object Events

- `events.on_activate(go, callback)` → `bool`. Calls `callback(go)` when the player presses **Use** while holding that object. Pass the object with the held `Rigidbody2D`.
- `events.on_break(go, callback)` → `bool`. Calls `callback(go, x, y)` once when the object's `Matter` component breaks. `x` and `y` are the world coordinates of the impact. An object returned by `world.spawn_chair` supports this event.

The return value indicates whether registration succeeded. Subscriptions are removed on unload. See the [quickstart](../quickstart.md) for a spotlight example.
