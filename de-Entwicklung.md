[[English|Development]] · **Deutsch** · [[Español|es-Desarrollo]]

# Entwicklung

Der TRS Launcher ist Open Source (GPL-3.0). Aufbau, Build-Anleitung und Architektur stehen in der [README](https://github.com/theredstonee/TRS-Launcher/blob/main/README.de.md#selbst-bauen).

## Stack

- **Tauri 2** mit einem Rust-Kern (`src-tauri/crates/core`)
- **Nuxt 4** (Vue) als Oberfläche
- **TRS Client**: Java-Mods für Fabric, Forge und NeoForge (`client-mod/`) mit gemeinsamem Kern
- **TRS API**: der Server für Umhänge, Freunde und Online-Status

## Kurz

```sh
pnpm install
pnpm app:dev
```

Releases entstehen automatisch per GitHub Actions, wenn ein Versions-Tag (`v1.2.3`) gepusht wird. Der TRS Client hat einen eigenen, signierten Update-Kanal (Release `client-mod`), der ohne Launcher-Release aktualisiert werden kann.
