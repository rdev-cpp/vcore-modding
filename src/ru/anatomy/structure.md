# Файловая структура

Стандартная структура папки мода:

```text
Mods/MyMod/
├── info.json
├── main.lua
├── storage.json       (создается автоматически при вызове mod.save_data)
├── scripts/
│   └── helpers.lua    (подключается через require("scripts/helpers"))
└── assets/
    ├── icon.png
    └── shoot.wav
```

## Правила путей

- Точка входа всегда `main.lua` в корне папки мода.
- Функции `mod.load_sprite`, `mod.load_texture`, `mod.load_sound`, `mod.read_text` принимают путь относительно папки мода (например, `"assets/icon.png"`).
- `require("sub/file")` также ищет `.lua` относительно папки мода. Выход за пределы папки через `..` запрещен.
