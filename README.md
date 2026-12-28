# Minimap fix for Expanded Japan: W's Vanilla+

A small DLL for Total War: SHOGUN 2. It puts the minimap right on the enlarged Sengoku map of [Expanded Japan: Maps & Clans](https://steamcommunity.com/sharedfiles/filedetails/?id=3864884432) (W's Vanilla+, 3 of 6).

## What it fixes
- Castle pins sit in the right place on the minimap.
- A click on the minimap takes the camera to that place.
- The camera marker shows where you are looking.

The mod runs without it. Only the minimap is off then.

## Install
1. Close the game.
2. Download [W_minimap_fix.zip](https://github.com/kenriverstone765/Shogun-2-Expanded-Japan-Minimap-Fix/releases/latest/download/W_minimap_fix.zip) and unpack it.
3. Copy `version.dll` and `hokkaido_minimap.ini` into the game folder, next to `Shogun2.exe`. In Steam: right click the game, Manage, Browse local files.
4. Start the game and load a campaign on this map.

To remove it, close the game and delete the two files.

## Good to know
- It switches itself on only for this map. The base game's map, Rise of the Samurai, Fall of the Samurai and the maps of other mods stay as they are.
- It changes no game files and no saves.
- It works alone and together with Eyshma's [Fixing and Convenience Project](https://github.com/Psychocrysma/Total-War-Shogun-2-Fixing-and-Convenience-project) (tested with 0.9.2), which is strongly recommended as well.
- When it works, `hokkaido_minimap.log` in the game folder says "Minimap fix ON".
- `enabled=0` in `hokkaido_minimap.ini` switches it off.
- Linux and Steam Deck, not tested: launch options `WINEDLLOVERRIDES="version=n,b" %command%`, or `WINEDLLOVERRIDES="dinput8,version=n,b" %command%` together with Eyshma's DLL.

SHA-256 of `version.dll` 1.2: `4706294554594cffc433bb8fa63c613b1eff720c26dd6099c72efdb4435a6210`
