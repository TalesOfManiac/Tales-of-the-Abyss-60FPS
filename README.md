# Tales of the Abyss – Improved 60 FPS Mod

**Version 1.1** · PS2 / PCSX2 · USA

This improved 60 FPS patch was developed by TalesOfManiac (Projekt Abyss PL). The entire game was completed with the original v1.0 mod, and issues encountered during that playthrough were fixed along the way.

## Features
- 60 FPS in battles, towns, dungeons and on the world map.
- Fixes the freeze during the conversation with Van in Belkend and several other crashes encountered with the previous 60 FPS patch.
- v1.1 improves terrain streaming to reduce camera stutter while rotating on foot on the world map.
- Pre-rendered movies retain their original frame rate.

## Compatibility
- Game: Tales of the Abyss (original, unmodified USA disc)
- Serial: `SLUS-21386`
- PCSX2 game CRC: `14FE77F7`
- v1.0 was tested on PCSX2 2.9.268 at normal speed (16:9). v1.1 has targeted world-map tests on PCSX2 2.9.271 with EE +3; full-game regression and flight testing with that setting remain pending.

## Installation
1. Download the ZIP from [the latest release](https://github.com/TalesOfManiac/Tales-of-the-Abyss-60FPS/releases/latest).
2. Close the game, back up your previous 60 FPS PNACH, and extract `SLUS-21386_14FE77F7_60FPS.pnach` into your PCSX2 `cheats` folder.
3. Enable cheats for the game and turn on **60 FPS - R27a QA**.
4. Disable other 60 FPS patches to avoid conflicts.
5. For this game only, set **EE Cycle Rate to +3 (300%)** for v1.1. Keep widescreen 16:9 enabled and texture dumping disabled.
6. Restart PCSX2 and load a normal in-game save.

See the [v1.1 release notes](https://github.com/TalesOfManiac/Tales-of-the-Abyss-60FPS/releases/tag/v1.1) for the changes and test conditions. The [v1.0 release](https://github.com/TalesOfManiac/Tales-of-the-Abyss-60FPS/releases/tag/v1.0) remains available.

The mod is provided as a PNACH patch only. No game ROM or ISO is included.

## Report issues
Please include your mod and PCSX2 versions, game CRC, EE Cycle Rate, the location or scene where the issue occurred, and steps to reproduce it.

**TalesOfManiac** · [talesofmaniac.pl](https://talesofmaniac.pl)
