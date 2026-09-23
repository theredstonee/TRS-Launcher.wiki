**English** · [[Deutsch|de-Installation]] · [[Español|es-Instalación]]

# Installation

## Requirements

- Windows 10 or 11 (64-bit)
- A Microsoft account that owns **Minecraft: Java Edition**
- An internet connection for the first setup (game files and Java are downloaded automatically)

## Installing

1. Download `TRS-Launcher_<version>_x64-setup.exe` from the [releases page](https://github.com/theredstonee/TRS-Launcher/releases).
2. Run it. The launcher installs **for your Windows user only**, so you don't need administrator rights.
3. You'll then find TRS Launcher in the Start menu.

### "Windows protected your PC"

Until the installer is code-signed, Windows SmartScreen shows this message. Click **More info → Run anyway**. Code signing through the SignPath Foundation has been applied for.

## Updates

The launcher updates itself quietly in the background:

- At startup, and every few hours after that, it looks for a new version and downloads it in the background. A small ring in the title bar shows the progress.
- Once the update is ready, **Restart to update** appears in the title bar. One click installs it (after checking its signature) and restarts the launcher.
- Games that are running keep running.

The [[TRS Client|TRS-Client]] has its own signed update channel and is updated automatically before a game starts, with no launcher update needed.

## Where is my data?

Everything lives in `%APPDATA%\TRS-Launcher`:

| Folder / file | Contents |
|---|---|
| `instances\` | your instances with worlds, mods and screenshots |
| `libraries\`, `assets\`, `versions\` | shared game files |
| `java\` | Java versions installed automatically |
| `skins\` | your skin library |
| `client-mod\` | downloaded TRS Client updates |
| `accounts.json` | accounts (tokens encrypted with Windows DPAPI) |
| `trs-api.json` | your sign-in to the TRS services, only if you use them (also encrypted with DPAPI) |

## Uninstalling

Go to **Windows Settings → Apps → TRS Launcher → Uninstall**. Your data in `%APPDATA%\TRS-Launcher` is kept and can be deleted by hand. If you used the TRS services, delete your data on the TRS server first under **Settings → Privacy → Delete all TRS data**.
