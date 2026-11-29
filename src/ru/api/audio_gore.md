# Audio и Gore (`audio`, `gore`)

## Audio (`audio`)

Громкость автоматически умножается на настройку эффектов (`CoreDials.Sfx`).

- `audio.play(clip, volume, pitch)` — проигрывает загруженный `AudioClip` (`volume` `0..1`, `pitch` `0.1..3.0`).
- `audio.play_sound(path, volume, pitch)` — загружает звук по относительному пути и проигрывает его.

## Gore (`gore`)

Методы спавна крови и эффектов:

- `gore.burst(x, y, dx, dy, cone, volume, speed)`
- `gore.radial(x, y, volume, speed)`
- `gore.explosion(x, y, power)`
- `gore.backdrop(x, y, dx, dy, volume)` — пятно крови на фоне.
- `gore.vomit(x, y, dx, dy)`
- `gore.smear(x, y, nx, ny, vx, vy, amount)`
- `gore.pool(x, y, volume)` — лужа крови.
