# Smash 64 for Old 3DS (unofficial beta)

Because the original 3DS deserves a Smash 64 too.

This is an unofficial fork of [2gifts' New 3DS port](https://github.com/2gifts/smash64-3ds), made with their permission, that squeezes the game onto the **Old Nintendo 3DS, 3DS XL and 2DS**. It's a native port built from the game's decompilation: the game runs on the ARM11 CPU and draws through the PICA200 GPU, with no emulator in between.

> **Beta.** It runs and it's playable, but it is not smooth like the New 3DS version. Read "What to expect" before you build it.
>
> **Own a New 3DS?** Use the [original port](https://github.com/2gifts/smash64-3ds). It runs far faster there, because the Old 3DS has about a third of the CPU speed and no extra core.

## What to expect

The Old 3DS is a small, slow console, and this port is honest about it:

- **Menus and title screen:** about 50 to 60 FPS.
- **Fights:** usually around 20 FPS on screen. Lighter scenes can reach 30.
- **Game speed:** when the console falls behind, the port skips drawing some frames instead of slowing the game down. The picture is choppier than the game speed, but matches stay much closer to normal speed.
- **Audio:** mostly smooth, with some slight stutter in team battles.
- **3D slider:** it works, but every frame is drawn twice, so leave it off for the best speed.

## Known issues

- The opening logos run slowly and the intro is out of sync with its music.
- Yoshi's egg (the up special) shows as a black egg.
- Grab is on ZL/ZR in the original port, and the Old 3DS has no ZL/ZR, so grab isn't reachable yet.
- The C-stick options need a New 3DS and do nothing on Old 3DS.
- Local and wireless multiplayer are not implemented.

## Features

- Original single-player modes and Versus against CPU opponents.
- Full-height 4:3 gameplay, with optional widescreen.
- A bottom-screen HUD with character portraits, damage, stocks or scores, plus touch buttons for view and control options.
- Saves, saved preferences and native audio.
- Two installable versions with separate saves: Smash 64 (unlock things by playing, or import your N64 save) and Smash 64: All Unlocked.

## Installation

This is a source release. You need your own **US 1.0 Super Smash Bros. ROM** (.z64, .n64 or .v64) to build the CIA files. No ROM, extracted game assets, save files or prebuilt game binaries are distributed here.

**Easiest (Windows):** download the CIA Builder zip from [Releases](https://github.com/rshafiqur165-pixel/smash64-o3ds/releases), extract it, double-click `Build Smash 64 CIA.bat`, and choose your ROM. The first build downloads the pinned tools and takes 10 to 30 minutes. It produces both CIA files and explains the last steps.

> **Extracting the zip:** it holds about 11,000 small files, and Windows' built-in "Extract All" can take very long. Use [7-Zip](https://www.7-zip.org/), or run `tar -xf <zip file>` in PowerShell.

Developers can follow the [build guide](docs/BUILD-3DS.md) instead.

1. Copy `Smash64-New3DS.cia` and/or `Smash64-New3DS-Unlocked.cia` to the SD card of your homebrewed Old 3DS. (The file names still say "New3DS". That's a leftover from the original port. These are the Old 3DS builds.)
2. Open FBI, select each CIA, and choose **Install CIA**.
3. Launch Smash 64 from the HOME Menu. The All Unlocked version's icon has an ALL badge.
4. For audio, `/3ds/dspfirm.cdc` must be present. Current Luma3DS can dump it from your own console (Rosalina, then Miscellaneous options, then Dump DSP firmware).

Saves, settings and reports live in `/3ds/ssb64/` (and `/3ds/ssb64-unlocked/` for All Unlocked). Back these folders up before updating. An optional N64 `.srm` save can be imported when building (see the build guide). Otherwise Smash 64 starts with a fresh save. Exit with the HOME button.

The title IDs are `000400000FF65000` and `000400000FF65100`, so this fork installs alongside the New 3DS port. Neither can replace Super Smash Bros. for Nintendo 3DS.

## Controls

| Input | Action |
| --- | --- |
| Circle Pad | Move; tap up to jump when enabled |
| A / B | Attack / special |
| X or Y | Jump |
| L or R | Shield |
| D-pad Up | Taunt |
| Start | Pause |
| D-pad, on fighter select | Costume color (like the N64 C buttons) |

Tap **CONTROLS** on the bottom screen to switch tap jump on or off. Tap **VIEW** for 4:3 or widescreen, and **FPS** for performance details. Options save automatically.

**Quitting a match:** press **Start** to pause, then hold **A + B + L** (or R). The N64 combo also needs the R button, which the Old 3DS doesn't have, so this fork uses a shorter one.

## Building and contributing

The [Windows build guide](docs/BUILD-3DS.md) covers the toolchain and ROM requirements. The `3ds/` directory contains the platform code and build tools, and the root `src/` directory contains the game code. Dependencies are pinned as Git submodules. Please do not submit ROMs, extracted assets, saves, firmware or compiled game packages in issues or pull requests.

Bug reports are most useful with the console model (Old 3DS, XL or 2DS), stage, fighters, display mode, 3D slider setting, and what you saw. If a build fails, attach the `build-log.txt` from the builder.

## Credits

- **[2gifts](https://github.com/2gifts/smash64-3ds)** for the original New 3DS port this fork is based on, and for permission to make it.
- [ssb-decomp-re](https://github.com/VetriTheRetri/ssb-decomp-re) and its contributors for the original decompilation.
- [JRickey's BattleShip](https://github.com/JRickey/BattleShip) for the native engine, asset and audio work this port builds on.
- The [SM64 3DS graphics backend](https://github.com/mkst/sm64-port/tree/3ds-port), devkitPro, libctru, citro3d and the 3DS homebrew community.

Component licenses and notices are retained in [3ds/licenses](3ds/licenses) and the upstream sources. The graphics backend permits source distribution, not binary redistribution, so this repository publishes source only. Original game and HOME Menu artwork belong to Nintendo / HAL Laboratory. This is an unofficial fan project, not affiliated with or endorsed by Nintendo.
