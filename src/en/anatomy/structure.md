# Folder Structure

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

- The root must contain `info.json` and `main.lua`. Additional Lua files and an `icon.png` or `icon.jpg` are optional.
- `assets/` can contain subfolders and `.lua`, `.json`, `.txt`, `.png`, `.jpg`, `.jpeg`, `.wav`, `.ogg`, and `.mp3` files. These are the packer's accepted extensions. Individual game APIs have their own format support.
- `mod.load_sprite("assets/lamp.png", 32)` loads a sprite. `require("helpers")` loads `helpers.lua` from the root, and `require("assets/helpers")` looks in `assets/`.
- The [packer](../workshop.md) puts `info.json` and `main.lua` at the archive root. Place the finished `MyMod.vcmod` in `Mods/`.
