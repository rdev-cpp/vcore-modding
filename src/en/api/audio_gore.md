# Audio & Gore (`audio`, `gore`)

## Audio (`audio`)

Playback volume is scaled by `CoreDials.Sfx`.

- `audio.play(clip, volume, pitch)` (`volume` `0..1`, `pitch` `0.1..3.0`)
- `audio.play_sound(path, volume, pitch)`

## Gore (`gore`)

- `gore.burst(x, y, dx, dy, cone, volume, speed)`
- `gore.radial(x, y, volume, speed)`
- `gore.explosion(x, y, power)`
- `gore.backdrop(x, y, dx, dy, volume)`
- `gore.vomit(x, y, dx, dy)`
- `gore.smear(x, y, nx, ny, vx, vy, amount)`
- `gore.pool(x, y, volume)`
