[[English|Installation]] · **Deutsch** · [[Español|es-Instalación]]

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

Der Launcher aktualisiert sich still im Hintergrund:

- Beim Start und danach alle paar Stunden sucht er nach einer neuen Version und lädt sie im Hintergrund – den Fortschritt zeigt ein kleiner Ring in der Titelleiste.
- Ist das Update geladen, erscheint in der Titelleiste **Neu starten zum Aktualisieren**. Ein Klick installiert es (die Signatur wird geprüft) und startet den Launcher neu.
- Laufende Spiele laufen dabei weiter.

Der [[TRS Client|de-TRS-Client]] hat einen eigenen, signierten Update-Kanal und wird vor dem Spielstart automatisch aktualisiert – ganz ohne Launcher-Update.

## Wo liegen meine Daten?

Alles liegt unter `%APPDATA%\TRS-Launcher`:

| Ordner / Datei | Inhalt |
|---|---|
| `instances\` | deine Instanzen mit Welten, Mods, Screenshots |
| `libraries\`, `assets\`, `versions\` | gemeinsame Spieldateien |
| `java\` | automatisch installierte Java-Versionen |
| `skins\` | deine Skin-Sammlung |
| `client-mod\` | geladene TRS-Client-Updates |
| `accounts.json` | Accounts (Tokens mit Windows DPAPI verschlüsselt) |
| `trs-api.json` | Anmeldung bei den TRS-Diensten, nur wenn du sie nutzt (ebenfalls DPAPI-verschlüsselt) |

## Deinstallieren

Über **Windows-Einstellungen → Apps → TRS Launcher → Deinstallieren**. Deine Daten in `%APPDATA%\TRS-Launcher` bleiben erhalten und können von Hand gelöscht werden. Wenn du die TRS-Dienste genutzt hast, lösche vorher unter **Einstellungen → Datenschutz → Alle TRS-Daten löschen** auch deine Daten auf dem TRS-Server.
