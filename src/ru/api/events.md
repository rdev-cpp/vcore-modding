# Events (`events`)

Простая шина пользовательских событий для обмена данными внутри мода или между разными модами.

- `events.subscribe(event_name, callback)` — подписывает функцию на событие.
- `events.unsubscribe(event_name, callback)` — снимает подписку.
- `events.fire(event_name, arg)` — вызывает всех подписчиков события с переданным аргументом `arg`.

При выгрузке мода все его подписки автоматически удаляются (`ModEventBus.RemoveScript`).
