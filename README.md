# ASE-PluginCrashManager
Based on the original **PluginCrashManager** from the official ARK Server API plugins (ArkServerApi/ASE-Plugins, originally by Michidu): https://github.com/ArkServerApi/ASE-Plugins/tree/master/PluginCrashManager (MIT license, see `LICENSE`).


Detects server crashes, saves the world, and automatically restarts the server.

For ARK: Survival Evolved (ArkApi 3.56). 

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `SaveWorld`: When a crash is detected (via the Global.ReportCrash hook), save the world before restarting so nothing since the last scheduled save is lost. Uses bForceWaitOnSaveToComplete so the save actually finishes and is on...
- `ShouldRestart`: Automatically relaunches ShooterGameServer.exe (same command line) 10 seconds after a crash is detected, then kills the crashed process. If false, the server just stays down after a crash - you'd need to restart it...
- `SaveCrashLogs`: Before relaunching, wait for the game's crash report to be fully written and copy it, with ShooterGame.log, into ShooterGame/Saved/CrashArchive/<date>_<time>/. Without this the crash report was often cut off, because...
- `CrashLogWaitSeconds`: The longest to wait for the crash report to appear and stop growing, in seconds, after the ten-second head start. The restart happens as soon as it is complete, or when this runs out.
- `KeepCrashArchives`: How many crash archives to keep; the oldest are deleted.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/PluginCrashManager/` and run `plugins.load PluginCrashManager` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
