# Time и Log (`time`, `log`)

## Time (`time`)

- `time.get_delta_time()` -> `number`
- `time.get_fixed_delta_time()` -> `number`
- `time.get_unscaled_delta_time()` -> `number`
- `time.get_time()` -> `number`
- `time.get_unscaled_time()` -> `number`
- `time.get_time_scale()` -> `number`
- `time.set_time_scale(scale)` — управляет замедлением времени или паузой (`0`).
- `time.get_frame_count()` -> `number`
- `time.get_realtime()` -> `number`
- `time.after(seconds, callback)` (алиас `set_timeout`) -> `timer_id` — однократный вызов через `seconds`.
- `time.every(seconds, callback)` (алиас `set_interval`) -> `timer_id` — повторяющийся таймер.
- `time.clear_timer(timer_id)` — отмена таймера.

## Log

Глобальные функции вывода в консоль Unity (с префиксом `[Название мода]`):

- `log(msg)` / `Log(msg)`
- `log_warning(msg)` / `LogWarning(msg)`
- `log_error(msg)` / `LogError(msg)`
