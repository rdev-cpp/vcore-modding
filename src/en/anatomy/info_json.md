# Manifest `info.json`

`info.json` must exist at the root of your mod folder. Folders without it are skipped.

```json
{
  "id": "more_crates",
  "name": "More Crates",
  "version": "1.0.0",
  "author": "Velvetics",
  "description": "Collection of physical crates.",
  "dependencies": []
}
```

## Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | Unique identifier used to store enabled state (`vc.mod.<id>`). Defaults to folder name if empty. |
| `name` | `string` | Display name in the menu and log prefix. Defaults to `id` if empty. |
| `version` | `string` | Version string (defaults to `"1.0.0"`). |
| `author` | `string` | Author name. |
| `description` | `string` | Short description. |
| `dependencies` | `string[]` | Array of mod `id`s that must load before this mod. Circular dependencies fail with an error. |
