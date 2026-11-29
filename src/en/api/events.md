# Events (`events`)

Custom event bus for intra-mod or cross-mod communication.

- `events.subscribe(event_name, callback)`
- `events.unsubscribe(event_name, callback)`
- `events.fire(event_name, arg)`

All listeners belonging to a mod are automatically removed on unload.
