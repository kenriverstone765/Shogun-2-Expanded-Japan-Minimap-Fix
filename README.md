# Minimap fix for Expanded Japan: W's Vanilla+

A small DLL for Total War: SHOGUN 2, for the enlarged map of [Expanded Japan: Maps & Clans](https://steamcommunity.com/sharedfiles/filedetails/?id=3864884432). Castle pins sit in the right place on the minimap, a click on the minimap takes you there, and the camera marker shows where you are looking.

**[Download W_minimap_fix.zip](https://github.com/kenriverstone765/Shogun-2-Expanded-Japan-Minimap-Fix/releases/latest/download/W_minimap_fix.zip)**

# How to install the two DLLs, step by step

This guide is for people who have never used GitHub. You need no account. You download two zip files, unpack them and copy four files into the game folder. It takes about five minutes.

| File | From | What it does |
|---|---|---|
| `version.dll` | this page | Minimap pins, clicks and camera marker on the enlarged map |
| `dinput8.dll` | [Eyshma's Fixing and Convenience Project](https://github.com/Psychocrysma/Total-War-Shogun-2-Fixing-and-Convenience-project) | Right chances for agent actions, borderless window, bigger interface on large screens, and fixes for battles (gates, walls, artillery, Fire by Rank) |

The mods run without them. The game plays better with both.

## 1. Download the two zip files

- **Minimap fix:** click [W_minimap_fix.zip](https://github.com/kenriverstone765/Shogun-2-Expanded-Japan-Minimap-Fix/releases/latest/download/W_minimap_fix.zip). The download starts right away.
- **Eyshma's DLL:** open [his download page](https://github.com/Psychocrysma/Total-War-Shogun-2-Fixing-and-Convenience-project/releases/latest), scroll down to **Assets** and click the file that ends with `install.zip`.

![Click the file that ends with install.zip](images/step1_download.png)

Take the files only from these two pages.

## 2. Unpack them

Open your Downloads folder. Right click the first zip file, choose **Extract All…**, then **Extract**. Do the same with the second one.

You now have two folders with these four files: `version.dll`, `hokkaido_minimap.ini`, `dinput8.dll` and `tws2fix.ini`.

## 3. Open the game folder

Close the game. In your Steam library, right click **Total War: SHOGUN 2**, then **Manage**, then **Browse local files**.

![Manage, Browse local files](images/step3_game_folder.png)

## 4. Copy the four files into it

Put them directly next to `shogun2.exe`, not into the `data` folder and not into a new folder. If Windows asks for permission, click **Continue**.

![The four files next to shogun2.exe](images/step4_copy.png)

## 5. Start the game

Start it through Steam as always. Two new files in the game folder show that the DLLs were loaded: `tws2fix.log` and `hokkaido_minimap.log`. Once a campaign on this map is running, the second one says "Minimap fix ON".

## Remove them again

Close the game and delete the four files. Your saves are not affected.

# If something does not work

- **There already is a `dinput8.dll` in the game folder.** It belongs to another mod, for example an older borderless window mod. Only one can be there. Eyshma's has a borderless window built in, so you can replace the old one.
- **No log files appear.** The files are in the wrong folder. They must be next to `shogun2.exe`.
- **The minimap is still off.** Check that Expanded Japan: Maps & Clans is ticked in the launcher. The fix switches itself on only for this map.
- **Linux and Steam Deck** (not tested): right click the game in Steam, Properties, and enter this under Launch options: `WINEDLLOVERRIDES="dinput8,version=n,b" %command%`

# Good to know

- The minimap fix leaves the base game's map, Rise of the Samurai, Fall of the Samurai and the maps of other mods as they are.
- It changes no game files and no saves.
- It works with or without Eyshma's DLL. Tested in game with 0.9.4. With both, this fix takes care of my map and Eyshma's takes care of all other maps. You do not need to change `tws2fix.ini`.
- Version 1.2 switches itself off next to Eyshma's 0.9.4. If you have both, take 1.3.
- `enabled=0` in `hokkaido_minimap.ini` switches it off.
- Eyshma's battle fixes are for single player. Remove `dinput8.dll` before you play multiplayer.

SHA-256 of `version.dll` 1.3: `155a166dcdc8b7fdfe9216b89dca840b1aa0735c347fd3e972730dc10ddcca5a`
