# Installation

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Ein Microsoft-Konto, das **Minecraft: Java Edition** besitzt
- Internet für die erste Einrichtung (Spieldateien und Java werden automatisch geladen)

## Installieren

1. Lade `TRS-Launcher_<version>_x64-setup.exe` von der [Release-Seite](https://github.com/theredstonee/TRS-Launcher/releases) herunter.
2. Starte die Datei. Der Launcher wird **nur für deinen Windows-Benutzer** installiert – Administratorrechte sind nicht nötig.
3. Den TRS Launcher findest du danach im Startmenü.

### „Der Computer wurde durch Windows geschützt“

Solange der Installer noch nicht code-signiert ist, zeigt Windows SmartScreen diese Meldung. Klicke auf **Weitere Informationen → Trotzdem ausführen**. Eine Code-Signatur über die SignPath Foundation ist beantragt.

## Updates

Der Launcher prüft beim Start, ob es eine neue Version gibt, und zeigt oben ein Band **„Update verfügbar“**. Ein Klick lädt das Update, prüft seine Signatur und startet den Launcher neu.

## Wo liegen meine Daten?

Alles liegt unter `%APPDATA%\TRS-Launcher`:

| Ordner | Inhalt |
|---|---|
| `instances\` | deine Instanzen mit Welten, Mods, Screenshots |
| `libraries\`, `assets\`, `versions\` | gemeinsame Spieldateien |
| `java\` | automatisch installierte Java-Versionen |
| `accounts.json` | Accounts (Tokens mit Windows DPAPI verschlüsselt) |

## Deinstallieren

Über **Windows-Einstellungen → Apps → TRS Launcher → Deinstallieren**. Deine Daten in `%APPDATA%\TRS-Launcher` bleiben erhalten und können von Hand gelöscht werden.
