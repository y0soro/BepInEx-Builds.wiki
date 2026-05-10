### Some plugin breaks after updating the game

If you have `UpdateInteropAssemblies = false` in your `BepInEx/config/BepInEx.cfg`, the game version-specific interop dlls required by plugins will not regenerate.

In that case, you should rename `BepInEx/{GameName}/interop` or ``BepInEx/interop`` folder to like `interop_backup` so BepInEx regenerates missing interop dlls.

If the game launches successfully and plugins are working again, you can then safely delete `interop_backup` and set `UpdateInteropAssemblies = true`.

### AutoTranslator not working after migrating

If you deleted the old `BepInEx/core` folder before but copied only `BepInEx/plugins` folder, one of the dependency (`XUnity.Common.dll`) of AutoTranslator will be missing in `BepInEx/core`.

Re-unpack XUnity.AutoTranslator bundle and any other plugins bundle that have dependencies spread in other places to have those dependencies properly installed.

Or just override existing BepInEx install with BepInEx build from BepInEx-Builds, the file structure is compatible.