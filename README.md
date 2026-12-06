# mtg12-nx — Magic: The Gathering — Duels of the Planeswalkers 2012 for Nintendo Switch

<!-- magic-series:start -->
## Other Magic / Duels ports for Nintendo Switch

These projects port the Xbox 360 games to Nintendo Switch. Each year needs its own
game files and installation steps. Check the requirements in the linked guide before starting.

| Game | Required original version | Project and installation guide |
|---|---|---|
| Duels of the Planeswalkers (2009) | Xbox 360 + required PC data | [m09-nx](https://github.com/IgnacioLeivaP/m09-nx#start-here) |
| Magic 2012 | Xbox 360 | [m12-nx](https://github.com/IgnacioLeivaP/m12-nx#start-here) |
| Magic 2013 | Xbox 360 | [m13-nx](https://github.com/IgnacioLeivaP/m13-nx#start-here) |
| Magic 2015 | Xbox 360 | [m15-nx](https://github.com/IgnacioLeivaP/m15-nx#start-here) |
<!-- magic-series:end -->

A static recompilation of the Xbox 360 XBLA game (title `58410B3F`) with Title Update #3,
built with ReXGlue and Renut's Direct3D renderer on deko3d. Your PC translates the game's
code to C++ and compiles it into a native Switch `.nro`.

**This repository is the source code and an installer, not the game.** You need your own
copy of the Xbox 360 game. No game data, generated code, shaders or NRO is distributed here.

## Start here

In short: install the programs once, put your game files in `input`, double-click
`build.bat`, copy the result to the SD card.

### 1. Install the programs (only once)

Open **PowerShell** and run these lines one by one (or install the same programs by hand):

```powershell
winget install Python.Python.3.12
```

```powershell
winget install Git.Git
```

```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Llvm.Clang --includeRecommended"
```

(The Visual Studio Build Tools bring the C++ libraries, CMake, Ninja and clang the build uses.)

Then install **devkitPro** with its [graphical installer](https://github.com/devkitPro/installer/releases)
(the `devkitProUpdater` `.exe`): keep the default folder `C:\devkitPro` and tick
**Switch Development**.

Restart the PC after installing everything. You do not need to install anything else:
`build.bat` installs the Python packages it needs and downloads the build dependencies
by itself (about 1.5 GB, only the first time).

### 2. Download this project

Click **Code → Download ZIP** at the top of this page and extract it to a **short folder
without special letters**, for example `C:\m12-nx` (long paths such as the Downloads
folder can break the compiler; `build.bat` tells you if the path is too long).

### 3. Put your game files in `input`

Copy into the `input` folder, **as they are** (whole folders are fine):

| What | File | Needed |
|---|---|---|
| The game (XBLA) | the package in `58410B3F\000D0000\`, about 520 MB | yes |
| Title Update #3 | `TU_1C422PV_000000C000000.00000000000O3`, about 2.2 MB | yes |
| DLC: Expansion Pack, Deck Packs 1–3, Multiplayer Pack | the packages in `58410B3F\00000002\` | no |
| Your icon for the Homebrew Menu | `icon.png` or `icon.jpg`, any size | no |

Files you already extracted also work (`default.xex`, `Data_Core.wad`, `default.xexp`,
`Update001.wad`). Compressed files (`.zip`, `.7z`) must be extracted first. Every file is
checked by its SHA-256; modified copies are rejected. The exact hashes are in
[install/games/mtg12.json](install/games/mtg12.json).

### 4. Optional: name, author and icon

Open `settings.ini` with Notepad to change the name and author shown in the Homebrew Menu,
or the path of the icon. The icon is cropped to a square and resized for you. You can
change them later and run `build.bat` again: only the NRO is rebuilt, in a few minutes.

### 5. Double-click `build.bat`

It checks the programs (and tells you how to install any that is missing), checks your
files, downloads the dependencies the first time and builds everything. The first build
takes a long time (one to several hours, depending on the PC); leave the window open.

If it stops with an error, read the message, fix it and double-click `build.bat` again:
the steps that already finished are not repeated. Everything is also written to
`output\build.log` (attach it if you ask for help).

### 6. Copy to the SD card and play

When it says **READY**, copy the `output\switch` folder to the root of the SD card (so the
game ends up in `sdmc:/switch/mtg12-nx/`). When updating, copy over the old files and do not
delete the folder on the SD card: your saves and settings live in it.

Start the game with **title takeover**: hold **R** while you open any installed game, then
pick Magic 2012 in the Homebrew Menu. From the Album it does not get enough memory.

## Features and limitations

- Campaign, local game, deck management, base decks and the five optional DLC packages.
- TU #3 and the worker idle-backoff fix required for reasonable match-loading speed.
- Language and Xbox / PlayStation / Switch button-icon settings, saved between runs.
- Menus hide the online, scoreboard, extras and download entries; startup content enumeration is hidden.
- Touch input, sound and Renut rendering; videos are skipped.
- The original Achievements entry remains and may do nothing.
- DLC status reports installed packages, not proof that every deck/campaign is usable.
- Button-icon changes require a restart; the menu does not yet show a restart notice.
- Validation status of this installer: [docs/VALIDATION.md](docs/VALIDATION.md).

## Advanced use

`build.bat` runs `py -3 install\install.py` and passes its arguments on. Useful options:
`--check` (only check programs and files), `--name`, `--author`, `--icon`, `--input`,
`--out`, `--jobs N`, `--redo <step>` and `--list-steps`; see `--help`. Technical details
of every step: [docs/BUILD.md](docs/BUILD.md).

## Layout and licenses

`app/` contains the port, `sdk/` its ReXGlue fork, `install/` the installer and game profile,
`tools/` the conversion/build tools, and `docs/` build and validation notes. `input/`,
`output/` and `deps/` are yours and the installer's; Git ignores them.

The port's own code is GPL-3.0-or-later, copyright Nispero 2026; see [LICENSE](LICENSE).
The SDK retains its BSD-3-Clause license and third-party notices. Renut reuse is recorded
in [THIRD_PARTY.md](THIRD_PARTY.md), together with the source projects and their licenses.
Shared engine/helper identifiers retain their upstream names; they do not include the
assets or complete ports of those other games.

Credits: ReXGlue/Xenia, StevenSND's Horizon layer, masterspike52's reNut, ChanseyIsTheBest's
renut-nx, renderbag's plume, hedge-dev's XenosRecomp, fincs/devkitPro's uam and deko3d, and
the reference ports listed in THIRD_PARTY.md.

This fan project is unaffiliated with Wizards of the Coast, Hasbro, Stainless Games,
Microsoft or Nintendo. The game and its trademarks belong to their respective owners.
Do not redistribute the game data or the generated installation folder.
