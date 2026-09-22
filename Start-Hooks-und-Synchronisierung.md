# Start-Hooks und Synchronisierung

> Diese Funktionen kommen mit Version 0.3.0.

## Start-Hooks

Für Fortgeschrittene: Befehle, die rund um den Spielstart ausgeführt werden.

| Hook | Wann |
|---|---|
| Vor dem Start | Bevor Minecraft startet |
| Wrapper | Wird vor den Java-Befehl gesetzt (z. B. für Profiler) |
| Nach dem Beenden | Wenn das Spiel geschlossen wurde |

Dazu kannst du eigene Umgebungsvariablen setzen.

## Synchronisierung

Teile Einstellungen zwischen allen Instanzen:

- `options.txt` (Grafik, Tasten, Sound)
- Serverliste
- Resourcepacks
- Befehls-Verlauf
- Kreativ-Hotbars

Pro Instanz kannst du einzelne Punkte „separat halten“.
