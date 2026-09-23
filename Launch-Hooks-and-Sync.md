**English** · [[Deutsch|de-Start-Hooks-und-Synchronisierung]] · [[Español|es-Hooks-de-inicio-y-sincronización]]

# Launch hooks and sync

You set both globally under **Settings → Default settings**, and each instance can override them.

## Launch hooks

For advanced users: commands that run around a game launch (through `cmd /C`).

| Hook | When |
|---|---|
| Before launch | Before Minecraft starts. If the command fails, the game doesn't start. |
| Wrapper | Put in front of the Java command line (for a profiler, for example) |
| After exit | Once the game has closed |

Your commands can use `%INST_ID%`, `%INST_NAME%`, `%INST_DIR%`, `%INST_MC_DIR%` and `%INST_JAVA%`. You can also set your own environment variables.

## Sync

Share settings across all your instances:

- `options.txt` (graphics, keys, sound)
- Server list
- Resource packs
- Command history
- Creative hotbars

In each instance you can "keep separate" any of these.
