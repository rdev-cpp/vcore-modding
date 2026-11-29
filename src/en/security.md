# Sandbox & Security

Scripts execute inside MoonSharp `CoreModules.Preset_SoftSandbox`.

## Allowed

- Standard Lua modules: `string`, `table`, `math`, `bit32`, `coroutine`, `os.time` / `os.clock`.
- Importing local `.lua` files inside the mod folder via `require("sub/module")`. Paths escaping the mod directory (`..`) throw a security exception.
- Asset loading and key-value persistence (`storage.json`) scoped to the mod's own directory.

## Blocked

- `io`, `os.execute`, `loadfile`, `dofile` are disabled.
- Direct filesystem access outside the mod folder.
- Arbitrary .NET types not registered via `UserData.RegisterType`.
