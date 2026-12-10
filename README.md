<p align="center"><img src="images/logo.png" alt="MCM_ONE" width="300"></p>

<h1 align="center">MCM ONE</h1>

**Motocross Madness (1998), ready for today's PCs.**

MCM_ONE is a free fan preservation project. It keeps the soul of the original Motocross Madness and makes it run on Windows 10 and 11 with new menus, modern graphics, and LAN multiplayer.

It runs from **your own copy** of Motocross Madness. No original game files are included here.

## Install

> **Installing Motocross Madness for the first time?** Don't install DirectPlay. If the original installer offers DirectX/DirectPlay, or Windows asks to turn on the DirectPlay feature, skip it. MCM_ONE has its own multiplayer and doesn't use DirectPlay.

1. Download **[mcm-one-launcher.exe](https://github.com/kamshaft/mcm-one/raw/main/mcm-one-launcher.exe)**.
2. Put it in your Motocross Madness **`GAME`** folder, right beside the original **`MCM.EXE`**:
   ```
   Motocross Madness\GAME\
       MCM.EXE                 <- the original game
       mcm-one-launcher.exe    <- put the launcher here
   ```
3. Run **mcm-one-launcher.exe** and click **Install**. It downloads `mcm-one.exe` into the same folder.
4. Click **Play**.

Every time you open the launcher, it checks for a new version. When there is one, click **Update**.

> **"Windows protected your PC"**: the launcher isn't code-signed, so Windows may warn you the first time. Click **More info**, then **Run anyway**.

## What's new

- **New menus** in 16:9, with controller support. The Classic menus are still there if you want them.
- **OpenGL renderer**: widescreen up to 4K at 60+ FPS, anti-aliasing, VSync, and better shadows and lighting.
- **LAN multiplayer**: host or join a race on your local network.
- **Tournament, Season and Custom Season**, including your own tracks.
- **HUD 2.0** (speedometer, stats, preload meter), **Roost 2.0**, **Exhaust smoke 2.0** and an optional **Physics 2.0**.
- **Baja with up to 30 AI riders**, podium name signs, and custom bike and rider skins.

## Settings

Settings are saved in `MCM_ONE.ini` in the `GAME` folder. Nothing is written to the registry, so the game folder can be copied to another PC as it is.

## To-do list

Planned work, in no fixed order:

- **LAN testing**: Supercross, Baja and Stunt events over LAN.
- **30-player multiplayer Baja**: up to 30 players in multiplayer Baja events. Single-player Baja already has 30 AI riders.
- **Multiplayer locked to 60 FPS**: every multiplayer race runs at the same fixed rate for all players. Single player keeps the VSync options.
- **In-game console**: press `~` for a see-through drop-down console to change things live, such as moving the sun or adding an AI rider.
- **Online multiplayer**: comes once LAN multiplayer is fully finished.

## Patch notes

See [Releases](https://github.com/kamshaft/mcm-one/releases) for what changed in each version. The launcher shows the same notes.

## Disclaimer

MCM_ONE is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Microsoft or Rainbow Studios. Motocross Madness is a trademark of its respective owners. You need your own copy of the original game.
