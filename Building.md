# Building (developers only)

You only need this if you want to compile the mod yourself. Players and server owners: skip this page.

## All versions (24 files)

```powershell
.\scripts\local\build-multiversion.ps1 -Loaders fabric,forge,neoforge,quilt -ContinueOnError:$false
```

This builds Fabric, Forge, NeoForge and Quilt for 1.21.11, 26.1, 26.1.1, 26.1.2, 26.2 and 26.3 into `dist/multiversion/`.

## Single loader

```powershell
.\scripts\local\build-multiversion.ps1 -Loaders fabric -ContinueOnError:$false
```

## Requirements

- Java 21 (Minecraft 1.21.11) and Java 25 (Minecraft 26.x)
- Gradle comes with the project (`gradlew.bat`) – no separate install needed
