[[English|Launch-Hooks-and-Sync]] · **Deutsch** · [[Español|es-Hooks-de-inicio-y-sincronización]]

# Start-Hooks und Synchronisierung

Beides stellst du global unter **Einstellungen → Standard-Einstellungen** ein und kannst es pro Instanz überschreiben.

## Start-Hooks

Für Fortgeschrittene: Befehle, die rund um den Spielstart ausgeführt werden (über `cmd /C`).

| Hook | Wann |
|---|---|
| Vor dem Start | Bevor Minecraft startet. Schlägt der Befehl fehl, startet das Spiel nicht. |
| Wrapper | Wird vor die Java-Kommandozeile gesetzt (z. B. für einen Profiler) |
| Nach dem Beenden | Wenn das Spiel geschlossen wurde |

In den Befehlen stehen dir `%INST_ID%`, `%INST_NAME%`, `%INST_DIR%`, `%INST_MC_DIR%` und `%INST_JAVA%` zur Verfügung. Dazu kannst du eigene Umgebungsvariablen setzen.

## Synchronisierung

Teile Einstellungen zwischen allen Instanzen:

- `options.txt` (Grafik, Tasten, Sound)
- Serverliste
- Resourcepacks
- Befehls-Verlauf
- Kreativ-Hotbars

Pro Instanz kannst du einzelne Punkte „separat halten“.
