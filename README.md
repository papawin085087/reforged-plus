# Reforged Plus

More movesets and fixes for ELDEN RING Reforged (ERR) 2.3.10.1: Wukong's staff moveset and armor (from Golden
Age), Vergil's Yamato (from the McKenyu Modpack), and more to come. Formerly Wukong Reforge.

This repository only hosts the releases for the launcher. There is no source code here.

## Install

1. Install **ELDEN RING Reforged 2.3.10.1** first.
2. Download [ReforgedPlusLauncher.exe](https://github.com/papawin085087/reforged-plus/releases/latest/download/ReforgedPlusLauncher.exe)
   and run it. If Windows shows "Windows protected your PC", click **More info → Run anyway**.
3. The launcher finds your ERR folder through Steam. It offers to move itself into that folder and puts a
   **Reforged Plus** shortcut on your desktop. If it can't find the folder, click **ERR folder...** and pick the
   folder that has the `Launch ELDEN RING Reforged` BAT files.
4. Tick the options you want (all optional), then click **PLAY**. The first time, it downloads and installs the mod
   (close the game first).

From then on, start the game with the **Reforged Plus** shortcut. **PLAY** checks for updates, installs them, and
starts ERR offline / Seamless Co-op. The launcher also updates itself (an old Wukong Reforge launcher renames itself to
Reforged Plus and swaps the desktop shortcut). **Uninstall** puts back every file it replaced.

## Options

| Option | What it does |
| --- | --- |
| Potato mode | For slow PCs: no grass, shadows, weather or wet effects |
| Yamato scabbard script | Yamato's scabbard moves between hand and hip |
| DisableActionRestrictions, CameraDistance, CameraOffset, Quest log, RemoveVignette, RemoveChromaticAberration, IncreaseAnimationDistance, Processor affinity, ERSS2, PostureBar | Optional DLL mods |

Seamless Co-op is included. Set `cooppassword` in `dll\offline\ersc_settings.ini` inside your ERR folder. Use the same
password as everyone in your group.

Play offline or in Seamless Co-op only.

## Spawn IDs

| Item | ID |
| --- | --- |
| Wukong staff | 80810000 (+1 to +10: 80810001-80810010) |
| Wukong armor | 8810000, 8810100, 8810200, 8810300 |
| Yamato | 98100000 |
