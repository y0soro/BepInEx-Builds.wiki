### AutoTranslator not working after migrating

If you deleted the old `BepInEx/core` folder before but copied only `BepInEx/plugins` folder, one of the dependency (`XUnity.Common.dll`) of AutoTranslator will be missing in `BepInEx/core`.

Re-unpack XUnity.AutoTranslator bundle and any other plugins bundle that have dependencies spread in other places to have those dependencies properly installed.

Or just override existing BepInEx install with BepInEx build from BepInEx-Builds, the file structure is compatible.