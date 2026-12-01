# Файловая структура

```text
MyMod/
├── info.json
├── main.lua
├── helpers.lua
├── icon.png
└── assets/
    ├── lamp.png
    └── click.wav
```

- В корне обязательны `info.json` и `main.lua`. Дополнительные Lua-файлы и иконка `icon.png` или `icon.jpg` необязательны.
- В `assets/` можно вложить подпапки и файлы `.lua`, `.json`, `.txt`, `.png`, `.jpg`, `.jpeg`, `.wav`, `.ogg` и `.mp3`. Это форматы, которые принимает упаковщик. Отдельные методы игры поддерживают свои форматы.
- `mod.load_sprite("assets/lamp.png", 32)` загружает спрайт. `require("helpers")` загружает `helpers.lua` из корня, а `require("assets/helpers")` ищет его в `assets/`.
- [Упаковщик](../workshop.md) создаёт архив с `info.json` и `main.lua` в корне. В папку `Mods/` нужно положить готовый `MyMod.vcmod`.
