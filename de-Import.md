[[English|Import]] · **Deutsch** · [[Español|es-Importar]]

# Import aus anderen Launchern

**Bibliothek → Importieren** findet deine Installationen automatisch:

| Quelle | Wo gesucht wird |
|---|---|
| Offizieller Minecraft Launcher | `%APPDATA%\.minecraft` (alle Profile) |
| Modrinth App | Datenbank der App, auch mit verlegtem Profilordner |
| CurseForge | `%USERPROFILE%\curseforge\minecraft\Instances` |
| Prism Launcher / MultiMC | deren `instances`-Ordner |

Mit **Ordner durchsuchen …** wählst du jeden anderen Ordner – z. B. von einem anderen Client oder ein Backup. Bei solchen Ordnern stellst du Version und Modloader vor dem Import selbst ein.

Eine Modpack-Datei (`.mrpack`) importierst du im selben Dialog, siehe [[Mods und Modpacks|de-Mods-und-Modpacks]].

## Was wird kopiert?

Welten, Mods, Configs, Resourcepacks, Shader, `options.txt` und die Serverliste. **Nie** kopiert werden Anmeldedaten anderer Launcher, Caches und Logs. Das Original bleibt unverändert.
