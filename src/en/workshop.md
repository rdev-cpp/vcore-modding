# Distribution & Workshop

The built-in Workshop client in the main menu is **currently disabled**.

## Installing and Sharing Mods

1. Package your mod folder (containing `info.json`, `main.lua`, and `assets/` if used) into a `.zip` archive.
2. To install, extract the mod folder into `Mods/` next to the game executable:
   ```text
   Velvetics-Core/
     Mods/
       MyMod/
         info.json
         main.lua
         assets/
   ```
3. Enable the mod in the main menu under **mods**.

Exclude generated `storage.json` files when packaging a mod for release.
