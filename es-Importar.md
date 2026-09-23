[[English|Import]] · [[Deutsch|de-Import]] · **Español**

# Importar desde otros launchers

**Biblioteca → Importar** encuentra tus instalaciones automáticamente:

| Origen | Dónde busca |
|---|---|
| Launcher oficial de Minecraft | `%APPDATA%\.minecraft` (todos los perfiles) |
| Modrinth App | La base de datos de la app, aunque hayas movido su carpeta de perfiles |
| CurseForge | `%USERPROFILE%\curseforge\minecraft\Instances` |
| Prism Launcher / MultiMC | su carpeta `instances` |

Con **Examinar carpeta…** puedes elegir cualquier otra carpeta, por ejemplo de otro cliente o de una copia de seguridad. En ese caso, eliges tú la versión y el cargador de mods antes de importar.

En el mismo diálogo puedes importar un archivo de modpack (`.mrpack`); consulta [[Mods y modpacks|es-Mods-y-modpacks]].

## ¿Qué se copia?

Mundos, mods, configuraciones, paquetes de recursos, shaders, `options.txt` y la lista de servidores. **Nunca** se copian los datos de inicio de sesión de otros launchers, ni cachés, ni registros. El original no se modifica.
