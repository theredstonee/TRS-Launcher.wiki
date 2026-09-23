[[English|Development]] · [[Deutsch|de-Entwicklung]] · **Español**

# Desarrollo

TRS Launcher es de código abierto (GPL-3.0). La estructura, las instrucciones de compilación y la arquitectura están en el [README](https://github.com/theredstonee/TRS-Launcher/blob/main/README.es.md#compilar-desde-el-código-fuente).

## Tecnologías

- **Tauri 2** con un núcleo en Rust (`src-tauri/crates/core`)
- **Nuxt 4** (Vue) para la interfaz
- **TRS Client**: mods de Java para Fabric, Forge y NeoForge (`client-mod/`) con un núcleo común
- **TRS API**: el servidor detrás de las capas, los amigos y el estado en línea

## En resumen

```sh
pnpm install
pnpm app:dev
```

Las versiones se compilan automáticamente con GitHub Actions al subir una etiqueta de versión (`v1.2.3`). El TRS Client tiene su propio canal de actualizaciones firmado (la versión `client-mod`), que se puede actualizar sin publicar una nueva versión del launcher.
