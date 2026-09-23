[[English|Launch-Hooks-and-Sync]] · [[Deutsch|de-Start-Hooks-und-Synchronisierung]] · **Español**

# Hooks de inicio y sincronización

Los dos se configuran de forma general en **Ajustes → Ajustes predeterminados**, y cada instancia puede sobrescribirlos.

## Hooks de inicio

Para usuarios avanzados: comandos que se ejecutan alrededor del inicio del juego (mediante `cmd /C`).

| Hook | Cuándo |
|---|---|
| Antes de iniciar | Antes de que arranque Minecraft. Si el comando falla, el juego no se inicia. |
| Wrapper | Se antepone a la línea de comandos de Java (por ejemplo, para un profiler) |
| Después de cerrar | Cuando el juego se ha cerrado |

En tus comandos puedes usar `%INST_ID%`, `%INST_NAME%`, `%INST_DIR%`, `%INST_MC_DIR%` y `%INST_JAVA%`. También puedes definir tus propias variables de entorno.

## Sincronización

Comparte ajustes entre todas tus instancias:

- `options.txt` (gráficos, teclas, sonido)
- Lista de servidores
- Paquetes de recursos
- Historial de comandos
- Barras rápidas del modo creativo

En cada instancia puedes «mantener por separado» cualquiera de ellos.
