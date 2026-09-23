**English** · [[Deutsch|de-TRS-Client]] · [[Español|es-TRS-Client]]

# TRS Client

The **TRS Client** is our own in-game mod. The launcher ships it and adds it to every matching instance automatically. Its menu and title screen have a redstone look and take on the launcher's theme and accent colour.

## Controls

| Key | What it does |
|---|---|
| **Right Shift** | Opens the TRS menu: modules as tiles, search, categories (HUD, PvP, Chat, World, Other), per-module settings, **Edit HUD** and HUD profiles |
| **V** (hold) | Zoom; the mouse wheel changes how far |
| **Left Alt** (hold) | Freelook (the module is off by default) |
| **B** / **N** | Add a waypoint / open the waypoint list |
| unbound | Toggle fullbright, switch HUD profile |

You can change every key in Minecraft's controls or in the module settings.

## Features

- **HUD**: FPS, CPS, keystrokes (WASD, mouse, space), ping, armour, potion effects, coordinates, clock, memory, server address, active resource packs, toggle sprint/sneak
- **HUD editor**: move and resize modules freely; they snap to the screen and to each other. Style each module (text shadow, background, colours with opacity and chroma)
- **HUD profiles**: keep several layouts (PvP, building, recording, …) and switch between them with a key
- **PvP**: reach, combo and speed displays, custom crosshair, hit colour, 1.7 animations, low fire, hitboxes, no hurt cam
- **World**: zoom, fullbright, freelook, block outline, a **minimap** and **waypoints** per world or server with distance, light beam and a death point
- **Chat**: timestamps, stacking of repeated messages ("(x3)"), Ctrl+click to copy; plus Auto GG and text hotkeys (both off by default and strictly limited)
- A redstone-styled **title screen** with an animated background (can be turned off)

## Supported versions

| Loader | Versions |
|---|---|
| Fabric / Quilt | 1.14.4 – 26.3 |
| Forge | 1.7.10, 1.8.9 – 1.12.2, 1.13.2 – 26.3 |
| NeoForge | 1.20.2 – 26.3 |

Not every minor version has its own build; if there's none for an instance, it simply starts without the TRS Client. Vanilla instances get the TRS Client through [[TRS Boost|TRS-Boost]]. Forge 1.7.10 and 1.13.2 have the menu but no TRS title screen.

## Updates

The TRS Client updates through its own signed channel: before a game starts, the launcher fetches the newest version for that instance if needed. If that doesn't work (for example when you're offline), it uses the bundled version. The current version is shown at the bottom of the launcher settings.

## Fair play

- No changes to reach or hitboxes, no auto-clicking.
- The minimap only shows loaded chunks: no X-ray, no cave view.
- Auto GG and text hotkeys are off by default and rate-limited (at most once a minute and once a second).

## Turning it off

Instance settings → **Installation** → **TRS** section → turn off "TRS Client".

## Server rules

Some servers don't allow certain client features (freelook or minimaps, for example). When in doubt, check the server's rules.
