[[English|Installation]] · [[Deutsch|de-Installation]] · **Español**

# Instalación

## Requisitos

- Windows 10 u 11 (64 bits)
- Una cuenta de Microsoft que tenga **Minecraft: Java Edition**
- Conexión a internet para la primera configuración (los archivos del juego y Java se descargan solos)

## Instalar

1. Descarga `TRS-Launcher_<version>_x64-setup.exe` desde la [página de versiones](https://github.com/theredstonee/TRS-Launcher/releases).
2. Ejecútalo. El launcher se instala **solo para tu usuario de Windows**, así que no necesitas permisos de administrador.
3. Después encontrarás TRS Launcher en el menú Inicio.

### «Windows protegió su PC»

Mientras el instalador no esté firmado, Windows SmartScreen mostrará este aviso. Haz clic en **Más información → Ejecutar de todas formas**. Ya se ha solicitado la firma de código a través de SignPath Foundation.

## Actualizaciones

El launcher se actualiza solo y sin molestar:

- Al arrancar, y después cada pocas horas, busca una versión nueva y la descarga en segundo plano. Un pequeño anillo en la barra de título muestra el progreso.
- Cuando la actualización está lista, aparece un botón en la barra de título para reiniciar y actualizar. Con un clic se instala (tras comprobar su firma) y el launcher se reinicia.
- Las partidas abiertas siguen funcionando.

El [[TRS Client|es-TRS-Client]] tiene su propio canal de actualizaciones firmado y se actualiza solo antes de iniciar una partida, sin necesidad de actualizar el launcher.

## ¿Dónde están mis datos?

Todo se guarda en `%APPDATA%\TRS-Launcher`:

| Carpeta / archivo | Contenido |
|---|---|
| `instances\` | tus instancias con mundos, mods y capturas |
| `libraries\`, `assets\`, `versions\` | archivos del juego compartidos |
| `java\` | versiones de Java instaladas automáticamente |
| `skins\` | tu colección de skins |
| `client-mod\` | actualizaciones descargadas del TRS Client |
| `accounts.json` | cuentas (tokens cifrados con DPAPI de Windows) |
| `trs-api.json` | tu sesión en los servicios TRS, solo si los usas (también cifrada con DPAPI) |

## Desinstalar

Ve a **Configuración de Windows → Aplicaciones → TRS Launcher → Desinstalar**. Tus datos de `%APPDATA%\TRS-Launcher` se conservan y puedes borrarlos a mano. Si has usado los servicios TRS, borra antes tus datos del servidor TRS en **Ajustes → Privacidad → Borrar todos los datos TRS**.
