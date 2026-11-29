# Time & Log (`time`, `log`)

## Time (`time`)

- `time.get_delta_time()` -> `number`
- `time.get_fixed_delta_time()` -> `number`
- `time.get_unscaled_delta_time()` -> `number`
- `time.get_time()` -> `number`
- `time.get_unscaled_time()` -> `number`
- `time.get_time_scale()` -> `number`
- `time.set_time_scale(scale)` — slow motion or pause (`0`).
- `time.get_frame_count()` -> `number`
- `time.get_realtime()` -> `number`
- `time.after(seconds, callback)` (alias `set_timeout`) -> `timer_id`
- `time.every(seconds, callback)` (alias `set_interval`) -> `timer_id`
- `time.clear_timer(timer_id)`

## Log

Global Unity console logging prefixed with `[Mod Name]`:

- `log(msg)` / `Log(msg)`
- `log_warning(msg)` / `LogWarning(msg)`
- `log_error(msg)` / `LogError(msg)`
