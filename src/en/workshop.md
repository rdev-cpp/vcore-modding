# Packaging and Sharing Mods

- [Download ModPacker.exe for Windows x64](https://github.com/rdev-cpp/VCore-ModPacker/releases/download/v1.0.0/ModPacker.exe)
- [Source code on GitHub](https://github.com/rdev-cpp/VCore-ModPacker)
- [EXE on Telegram](https://t.me/velveticsplace)

1. Launch `ModPacker.exe` and enter the path to your [mod source folder](anatomy/structure.md).
2. Read the console output. It lists the files checked and shows the results of parsing `info.json` and checking its field types. A successful run saves `MyMod.vcmod` next to the source folder.
3. Copy the intact `MyMod.vcmod` into `Mods/`. Use **open folder** in the main menu's mod screen to locate it.
4. Click **reload** in the mod menu and check that the mod is enabled.

Share the finished `.vcmod` file. Keep `storage.json` outside the source folder you give to the packer. The game checks Lua syntax and execution.
