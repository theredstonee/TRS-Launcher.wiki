**English** · [[Deutsch|de-Import]] · [[Español|es-Importar]]

# Importing from other launchers

**Library → Import** finds your installations automatically:

| Source | Where it looks |
|---|---|
| Official Minecraft Launcher | `%APPDATA%\.minecraft` (all profiles) |
| Modrinth App | The app's database, even if you moved its profile folder |
| CurseForge | `%USERPROFILE%\curseforge\minecraft\Instances` |
| Prism Launcher / MultiMC | their `instances` folder |

**Browse folder…** lets you pick any other folder, for example from another client or a backup. For those, you set the version and mod loader yourself before importing.

You can import a modpack file (`.mrpack`) in the same dialog; see [[Mods and modpacks|Mods-and-Modpacks]].

## What gets copied?

Worlds, mods, configs, resource packs, shaders, `options.txt` and the server list. Sign-in data from other launchers, caches and logs are **never** copied. The original stays untouched.
