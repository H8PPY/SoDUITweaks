# SoDUITweaks
UITweaks (formerly, RescaleUI) is a BepInEx plugin which allows you to re-scale the interface, cursor, and other various UI elements within the game. It also allows you to tweak certain aspects of the interface, and contains fixes and optimizations for the interface for itself.

> [!WARNING]
> When changing the mod for your own needs, be careful of what you patch! SoD is known for softlocking when patching certain elements even on PostFix with Harmony.

This mod requires "ConfigTweaks" made by Aidanamite, you can get the mod here: https://github.com/Aidanamite/ConfigTweaks

## Compiling
> [!NOTE]
> With dependencies, you will need to re-link them to your directory instead of mine. You can either edit the .csproj directly to resolve the dependency conflicts, or remove the old dependencies and replace them with your own.
> 
> For the second option: You can do this by selecting all of the dependencies, clicking remove, then adding them again manually.

For compilation, you need to use Visual Studio with .NET support added (specifically, .NET Framework 4.8). This should be added by default for any Visual Studio install, however make sure that you do have it by checking if the template "Class Library (.NET Framework)" exists when creating a new project.

With the note above, you may need to re-link dependencies, do so then follow the next step.

After that, you can choose your build configuration ("Release" or "Debug", stick with release for compiler optimizations), and then compile it. Then you can go into `bin/Release` (or `bin/Debug`), find specifically "SoD-UITweaks.dll", and drag that into your BepInEx plugins folder.
