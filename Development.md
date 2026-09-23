**English** · [[Deutsch|de-Entwicklung]] · [[Español|es-Desarrollo]]

# Development

TRS Launcher is open source (GPL-3.0). Structure, build instructions and architecture are in the [README](https://github.com/theredstonee/TRS-Launcher#building-from-source).

## Stack

- **Tauri 2** with a Rust core (`src-tauri/crates/core`)
- **Nuxt 4** (Vue) for the interface
- **TRS Client**: Java mods for Fabric, Forge and NeoForge (`client-mod/`) with a shared core
- **TRS API**: the server behind capes, friends and online status

## In short

```sh
pnpm install
pnpm app:dev
```

Releases are built automatically by GitHub Actions when a version tag (`v1.2.3`) is pushed. The TRS Client has its own signed update channel (the `client-mod` release), which can be updated without a launcher release.
