# Introduction

Lua modding in **Velvetic's Core** runs on **MoonSharp** (Lua 5.2 inside Unity). Mods are loaded from the `Mods/` folder next to the game executable (or project root in the editor) without recompiling C#.

## Capabilities

- Spawn and control props, weapons (`Arsenal`), vehicles (`Vehicles`), humans (`Anatomy`), syringes, and radiation.
- Create custom syringes with custom fluid colors and Lua injection callbacks (`world.create_custom_syringe`).
- Add custom items to the native right-click context menu (`world.add_context_action`).
- Build screen-space HUDs (panels, buttons, text, progress bars via `UI`).
- Assemble 2D contraptions and vehicles using `HingeJoint2D`, `SpringJoint2D`, `WheelJoint2D`, `DistanceJoint2D`, and `FixedJoint2D`.
- Listen to collisions, triggers, clicks, and schedule timers.
- Persist mod data per mod in `storage.json`.
- Register items into the in-game `SpawnShelf` (`Q` menu).

## Sandbox

Scripts run under MoonSharp `SoftSandbox`: direct `System.IO`, network access, and file access outside the mod's own folder are blocked. See [Sandbox & Security](security.md).
