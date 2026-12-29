<p align="center"><img src="images/logo.png" alt="MCM ONE" width="300"></p>

<h1 align="center">MCM ONE</h1>

<p align="center"><a href="https://recomplauncher.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a></p>

**Motocross Madness (1998), ready for today's PCs.**

**MCM ONE** is a free fan preservation project. It keeps the soul of the original Motocross Madness and makes it run on Windows 10 and 11 with new menus, modern graphics, and LAN and online multiplayer.

It runs from **your own copy** of Motocross Madness. No original game files are included here.

## Install

1. **Install Motocross Madness** from your original CD, if it isn't installed already. If the installer offers DirectX/DirectPlay, or Windows asks to turn on DirectPlay, skip it. **MCM ONE** doesn't need it.
2. **Download [mcm-one-launcher.exe](https://github.com/kamshaft/mcm-one/raw/main/mcm-one-launcher.exe)** and move it into your Motocross Madness folder, the folder where **`MCM.EXE`** is.
3. **Run mcm-one-launcher.exe.** Windows may say "Windows protected your PC" because the launcher isn't code-signed: click **More info**, then **Run anyway**.
4. **If the launcher says SETUP NEEDED**, it can't find the game: click **Setup** and pick your Motocross Madness GAME folder (the one with **`MCM.EXE`** in it). The launcher remembers it.
5. **Click Install.**
6. **Click Play.**

That's it. You only add the launcher; it downloads everything else. After installing, the folder looks like this:
```
Motocross Madness\
    MCM.EXE                        <- the original game (already there, never changed)
    mcm-one-launcher.exe           <- the one file you add
    mcm-one.exe                    <- downloaded by the launcher: MCM ONE itself
    mcm-one-eos.exe                <- downloaded by the launcher: online play helper
    EOSSDK-Win64-Shipping.dll      <- downloaded by the launcher: Epic's online library
    mcm-one.ini                    <- made on first run: your settings
    mcm-one-launcher.ini           <- made on first run: launcher settings
```

**Using [RecompLauncher](https://recomplauncher.com)?** Each release also has `MCM_ONE-vX.Y.Z-Windows-x64.zip` for it. Point RecompLauncher's Easy Setup at your Motocross Madness folder (the CD, a copy of the CD, or the installed game). It copies the game files (about 750 MB) next to MCM ONE once, then Play starts the game. RecompLauncher keeps MCM ONE up to date, so you don't need mcm-one-launcher.exe there. Windows only.

**Updates:** open the launcher. It checks for a new version every time, and when there is one, click **Update**. The launcher itself is updated by the game: after an update, the next time you start the game it swaps in the new launcher (from MCM ONE 0.7.67).

## What's new

#### Runs on modern Windows
- Runs on Windows 10 and 11 with no wrappers or extra DLLs. The old DirectX 5 graphics are replaced with OpenGL.
- Widescreen at 720p, 1080p, 1440p and 4K, fullscreen or windowed, at 60+ FPS. VSync: On, 60 FPS or Off.
- 24-bit colour, so no more colour banding on the terrain.
- Portable: settings live in an ini file, nothing goes in the registry, and the original game files are never changed.

#### New menus
- A modern 16:9 menu system in the original Motocross Madness colours. The Classic menus are still there if you want them.
- A title screen with PRESS START and blowing dust. Press a controller button to use the menus with your pad, or any key or a click for keyboard and mouse.
- Every track listed A-Z with its own preview picture, plus laps, opponents, quarry time, Supercross track set and stadium, and Baja course, gate count and laps.
- Quick track picking: press a letter on the keyboard to jump to the first track starting with it. Arrows, d-pad and the mouse wheel also work, and the list wraps around.
- Tracks in .zip files: drop a downloaded track's .zip into its event folder (for example `TERAFORM\NATIONAL`) and it shows up in the track list. No unzipping needed. Delete the .zip and the track is gone again.
- Tournament, Season and Custom Season: build your own calendar, including your own tracks.
- New loading screen, pause menu, results screen and Track Records screen.
- Rider & Bike screen with a rotating 3D preview, custom bike and rider skins from your own PNG files, and tabs for the Garage, Physics 2.0 and Profiles.
- Options tabs for Game, Graphics, Graphics 2.0, HUD, Sound and Controls, each with Restore Defaults.
- Sound options: choose the output device (speakers or headset; the game offers a quick restart to switch to it), an Overall volume that plays a sample sound as you change it, and a separate Menu sound volume.
- Menu sounds and background ambience, using the game's own sounds.

#### Controllers
- Xbox and PlayStation pads work everywhere, including all the menus.
- Analog throttle on the right trigger and smooth analog steering.
- In-race camera controls on the pad: camera type, rotate with the right stick, click to reset.
- Rumble on crashes and collisions.
- PgUp and PgDn cycle the camera through the riders in live race order.

#### HUD 2.0
- New stats panel, plus an analogue or digital speedometer, each sized 50-200%.
- Preload meter that shows the lean-flick "preload pop".
- Arrow 2.0: a new orange dart-style direction arrow, or the Classic one.
- AI rider name labels can be resized (50-300%).
- Behind leader: your gap to the leader, live all around the track in National and Supercross, and at each gate in Baja.
- Shows which physics is in use under the stats panel.
- Track mini map (National and Supercross): the track, every rider with their place, and an arrow on the start / finish line.
- Race messages (camera, On / Off switches, Final Lap...) in white at the bottom centre instead of small green text.

#### Graphics 2.0
Everything is on by default and can be switched off.
- Anti-aliasing (MSAA, SSAA, FXAA) and alpha to coverage.
- Lens flare that hides behind hills, a soft sky, and less shimmering on distant ground.
- Terrain detail: a fine grain over the ground texture up close, so the old blurry terrain looks sharper when you ride over it. It fades out in the distance, so no repeating pattern.
- Shadows for AI riders, start/finish gates and Baja gates. Sharper bike and rider shadows that merge cleanly and fade in a hill's shade.
- Better lighting and smooth shading on the bikes and riders.
- Roost 2.0: better dust from the tires, coloured by the ground under each tire (snow, sand, mud...). Crash dust takes the ground colour too. Dust also darkens in the shadows of gates and other riders.
- Exhaust smoke 2.0: denser smoke while riding, plus idle smoke and puffs from the countdown.
- Remastered podium and start/finish gate textures.
- Smooth animation: the rider's stunts and crashes blend from pose to pose instead of snapping (the original animations ran at only 15-20 frames per second).
- No more flickering wheel hubs.

#### Finish fireworks
- As the leader rides the final stretch, two ground fireworks on both sides of the finish gate go off: colourful spark fountains and rockets bursting above the gate, twice as tall as the gate.
- They really light up the track, the gate and the riders around them, and keep going until the last rider finishes and on through the podium.
- Two small yellow streamers on both sides of the podium.
- In National, Supercross and Baja races, each with its own on/off checkbox in Options > Game (all on by default).

#### Gameplay
- Physics 2.0 (off by default): three profiles, A, B and C. Profile A is tuned for calmer landings, quicker lean, stronger brakes and steadier steering over bumps; Profile B has stronger brakes, less bounce, less lean and stricter crashes; Profile C starts as an exact copy of the original physics and can be tuned in mcm-one.ini. The panel in Rider & Bike describes what each profile changes.
- Baja with up to 30 AI riders, a finish gate on the last lap, and a fix for tied podium places.
- Baja gate smoke: blue smoke on both sides of your next waypoint gates, so you can see where they are and which way they face from far away, and red smoke on the start/finish gate when it starts another lap (on/off in Options > Game).
- Podium name signs, and the podium can no longer be skipped by accident.
- Opponent count can be set for every event.
- New AI rider names, shuffled every race from a list of 33:
  - always racing (when there are enough riders): DOBBO, MXDIRT, SPAWN, KAM, BRUCEATK, AMA KING, RONRON;
  - the rest are picked at random: RICKY (Carmichael), RICK (Johnson), JEFF (Ward), JEREMY (McGrath), BOB (Hannah), DAVID (Bailey), BROC (Glover), DAMON (Bradshaw), JEAN-MICHEL (Bayle), MIKE (LaRocco), ELI (Tomac), DOUG (Henry), KEVIN (Windham), JOHNNY (O'Mara), COOPER (Webb), DONNIE (Hansen), RYAN (Dungey), CHAD (Reed), JAMES (Stewart), DANNY (LaPorte), EZRA (Lusk), TRAVIS (Pastrana), GUY (Cooper), KEN (Roczen), ERIC (Geboers), GREG (Albertyn).

#### LAN multiplayer
- Host or join a race on your local network. The old DirectPlay code isn't used.
- Joining finds the host automatically.
- Lobby with ready-up for 2-10 riders, or up to **30 riders in Baja (beta)**. The host picks the race.
- Synced countdown, grid, bumping, names and each player's rider and bike look.
- Tested on National races so far. Supercross, Baja and Stunt are still to be tested over LAN.

#### Online multiplayer (in testing)
- **Multiplayer > RACE ONLINE** lists every online race as a card: the track being raced, the number of riders and whether it's OPEN, FULL or IN PROGRESS.
- Join a race from its card, or press **HOST A RACE** to open your own room, named after you ("Kam's Race"). No passwords: anyone can join.
- Full rooms and races in progress are shown but can't be joined. After each race the room opens again, so new riders can join between races.
- In the race lobby, riders see the host's track picture with the event and laps across the top, the riders list and a big READY button. The host picks the track and settings.
- Runs on Epic Online Services. No Epic account or login needed.

#### Track auto-downloader (online and LAN)
- Don't have the host's track? Join anyway: JOIN works on every open room, and the track downloads straight from the host, right in the lobby. No hunting for files.
- **Auto** (the default) starts the download by itself. **Manual** shows a **DOWNLOAD TRACK** button with the size. Switch with the **Auto-download missing tracks** checkbox at the top right of the race lobby. The choice is remembered.
- A progress bar shows in the track picture, and the host sees "downloading 45%" next to your name. READY unlocks as soon as the track is in.
- The host sees a SENDING badge on the track picture while riders download. A track with missing files is never sent, and the host is shown what's missing.
- Zipped tracks arrive as their .zip, so deleting the .zip removes the track again. Loose tracks arrive as loose files.
- Takes a few seconds on LAN, and around 10 seconds online for a typical 4-6 MB custom track.
- Safe by design: it only sends the host's current track, never overwrites a file you already have, checks every file before installing it, and has a 64 MB limit.
- Downloaded tracks also work in Single Player, like any installed track.

## Settings

Settings are saved in `mcm-one.ini` in the game folder, beside `MCM.EXE` (made automatically if it is missing). Nothing is written to the registry, so the game folder can be copied to another PC as it is.

## To-do list

Planned work, in no fixed order:

- **LAN testing**: Supercross, Baja and Stunt events over LAN.
- **30-player multiplayer Baja (beta)**: built in 0.6.6. Needs testing with a big grid.
- **Multiplayer locked to 60 FPS**: every multiplayer race runs at the same fixed rate for all players. Single player keeps the VSync options.
- **In-game console**: press `~` for a see-through drop-down console to change things live, such as moving the sun or adding an AI rider.
- **Online multiplayer**: testing with real riders.

## Patch notes

See [Releases](https://github.com/kamshaft/mcm-one/releases) for what changed in each version. The launcher shows the same notes.

## Disclaimer

**MCM ONE** is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Microsoft or Rainbow Studios. Motocross Madness is a trademark of its respective owners. You need your own copy of the original game.
