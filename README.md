# Sonic Mania for the Miyoo Flip

Sonic Mania through the RSDK decompilation, set up for the Miyoo Flip running JimmyOS or Zlyme. The release zip copies straight onto the SD card. No game data is included: you add your own copy.

## Install

1. Download `Flip-SonicMania.zip` from the latest release and unzip it onto the root of the Flip's main SD card. It adds `Roms/Ports (PORTS)/Sonic Mania.sh` and the `sonicmania` folder.
2. Copy `Data.rsdk` from your copy of Sonic Mania into `Roms/Ports (PORTS)/sonicmania/`. It's in the game's install folder on PC. The Plus expansion's content isn't supported.
3. On the Flip, open Ports and start **Sonic Mania**.

Without `Data.rsdk` the port says where it goes and goes back to the menu.

## Flip settings

| Setting | Value | Why |
| --- | --- | --- |
| Developer menu | Off | Select would otherwise open the engine's debug menu in the middle of a game |

The game picks the Flip's 4:3 screen size itself on each start.

## Controls

D-pad or left stick moves, A/B/X/Y jump, down + jump spin-dashes, Start pauses.

## How this repo works

`port.lock` pins the PortMaster build by URL and SHA-256. `files/` holds the Flip launcher and settings. `build.py` downloads the pin, checks it, drops the x86_64 builds and writes the SD card zip. `names.txt` sets the game's name on the Flip's Ports list and its box art. Publishing a release on GitHub, such as `v1`, builds the zip in GitHub Actions and attaches it to the release.

The port is by the [PortMaster](https://portmaster.games) team, on the RSDK decompilations by Rubberduckycooly and the RSDKModding team. This repo only adds the Flip setup.
