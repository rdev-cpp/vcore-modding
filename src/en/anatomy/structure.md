# Folder Structure

```text
Mods/MyMod/
├── info.json
├── main.lua
├── storage.json       (created automatically by mod.save_data)
├── scripts/
│   └── helpers.lua    (loaded via require("scripts/helpers"))
└── assets/
    ├── icon.png
    └── shoot.wav
```

## Path Rules

- Entry point is always `main.lua` in the mod root.
- `mod.load_sprite`, `mod.load_texture`, `mod.load_sound`, `mod.read_text` take paths relative to the mod folder (e.g., `"assets/icon.png"`).
- `require("sub/file")` resolves `.lua` files relative to the mod folder. Traversing outside with `..` throws a security exception.
