<p align="center">
  <img src="media/logo.png" alt="Guardian Heroes HD Remaster" width="640">
</p>

<p align="center">
  <b>A native PC version of Guardian Heroes, rebuilt from the original Sega Saturn game and remastered in high definition.</b>
</p>

<p align="center">
  <a href="https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest"><img src="https://img.shields.io/github/v/release/faligame/Guardian-Heroes-HD-Remaster?style=for-the-badge&label=download&color=2ea043" alt="Download"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Steam%20Deck%20%7C%20macOS%20(experimental)-1f6feb?style=for-the-badge" alt="Platforms: Windows, Linux, Steam Deck, macOS (experimental)">
  <img src="https://img.shields.io/badge/fan%20project-non%20commercial-555?style=for-the-badge" alt="Fan project, non commercial">
</p>

<p align="center">
  <a href="README.es.md">🇪🇸 Leer en español</a>
</p>

> [!WARNING]
> **We will never ask you to paste commands into PowerShell or a terminal.** Fake accounts have posted malware like that in
> our GitHub comments: ignore it and do not run anything. Our downloads are only here on our GitHub and on
> [faligame.tv](https://faligame.tv).

---

## About the project

**Guardian Heroes HD Remaster** brings Treasure's 1996 beat 'em up RPG to modern PCs. It is a sister project of
[Parasite Eve HD Remaster](https://github.com/faligame/Parasite-Eve-HD-Remaster) and
[Parasite Eve II HD Remaster](https://github.com/faligame/Parasite-Eve-2-HD-Remaster).

This is **not an emulator**. The original Sega Saturn code (the SH-2 program with every module and overlay of the
game) has been statically recompiled into a native Windows executable, and the Saturn hardware the game talks to (the
VDP1 and VDP2 video chips, sound and CD) has been rewritten natively for PC. That makes it possible to improve the game
from the inside: HD art, widescreen, new fonts and languages.

This repository is the **public home of the project**: news, screenshots, progress and the **downloads** (in
[Releases](https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest)). It contains no source code and no game data: you need your own disc.

> ⭐ **Star** the repo and hit 👁️ **Watch** to follow development.

---

## Download

**[⬇️ Download the latest version](https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest)** — v0.1.0, the first public release.

| System | Package | Notes |
|---|---|---|
| Windows 10/11 64-bit | `win64.zip` | Unpack it and run **GHLauncher.exe** |
| Linux x86_64 | `linux-x86_64.tar.gz` or `.AppImage` | |
| Steam Deck | `.AppImage` | Add it to Steam as a *Non-Steam Game*. Not yet tested on a real Deck |
| macOS | `macos-universal.zip` | **Experimental and untested**, no launcher yet |

**You need** your own *Guardian Heroes* (USA) disc image as **.cue + .bin**, and a GPU with **Vulkan**.
The launcher checks your disc, copies its data and offers the **free HD pack** (~500 MB, encrypted and bound to your
disc). Game and HD pack updates arrive from the launcher or from the in-game menu.

In v0.1 the characters, enemies and effects still look as on the Saturn: their HD version will come in an HD pack
update. Windows may show *"Windows protected your PC"* (no paid code-signing certificate): *More info* → *Run anyway*.
Full notes and known issues are on the [release page](https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest).

---

## Features

### 🖥️ Native PC version
- **Static recompilation** of the North American release (MK-81035, V1.002) with our own SH-2 → C recompiler. The
  whole game runs natively: **zero instructions interpreted**.
- **No emulation**: the Saturn's video, sound and CD are rebuilt as native PC code, not emulated cycle by cycle.
- **Vulkan renderer** with a high internal resolution, windowed or fullscreen.
- **Your disc, imported once.** The launcher asks for your own disc image (.cue + .bin), checks that it is the right
  game by its fingerprint and copies its data. After that the game starts directly, without the disc.

### 🎨 HD remaster
- **16:9 widescreen.** Fights show more of the stage on both sides (426×224 instead of 320×224); menus and the title
  screen fill the width too.
- **HD textures by category**: characters and effects, stage backgrounds, portraits and fonts are replaced
  independently, and every one of them can be switched between **ORIGINAL | HD**.
- **Whole stage backgrounds** rebuilt from the disc layer by layer and remastered in one piece, recoloured live with
  the game's own palettes.
- **Vector fonts.** Dialogue and menus are drawn with real typefaces at full resolution, with proportional spacing
  and soft edges.
- **HD title logo** fitted to the original title screen.
- **One button to compare**: press **F9** (or **Back** on the pad) to see the game as it was on the **SEGA SATURN**,
  press it again to go back to the **HD Remaster**.

### 🌍 Languages
- **English, Spanish, French, German and Italian.** The European texts come from the official Xbox Live Arcade
  release, read from the player's own copy; the stage titles use the official translated names. Accents, ñ, ¡ and ¿
  included.

### ⚙️ PC options inside the game
- **PC Options** live inside the game's own options menu: resolution, widescreen, fullscreen, vsync, language and the
  HD switches, plus the game and HD pack updates. A small launcher installs the game, imports your disc and
  downloads the HD pack.

---

## Screenshots

### Sega Saturn vs HD Remaster

*Press **F9** in game to switch between them.*

**Title screen with the HD logo**

![Title screen with the HD logo](media/saturn_vs_hd/01_title.jpg)

**PC Options inside the game menu**

![PC Options inside the game menu](media/saturn_vs_hd/02_pc_options.jpg)

**Character select with the HD portraits**

![Character select with the HD portraits](media/saturn_vs_hd/03_character_select.jpg)

**Dialogue with vector fonts and the HD face (Spanish)**

![Dialogue with vector fonts and the HD face (Spanish)](media/saturn_vs_hd/04_dialogue.jpg)

**The Colosseum in 16:9 widescreen with HD backgrounds**

![The Colosseum in 16:9 widescreen with HD backgrounds](media/saturn_vs_hd/05_colosseum.jpg)

### HD Remaster in 16:9

<p align="center">
  <img src="media/screenshots/01_tavern.jpg" width="49%">
  <img src="media/screenshots/02_tavern_fight.jpg" width="49%">
  <img src="media/screenshots/03_town.jpg" width="49%">
  <img src="media/screenshots/04_town_beam.jpg" width="49%">
  <img src="media/screenshots/05_town_magic.jpg" width="49%">
</p>

---

## Roadmap

| Status | Feature |
|:---:|---|
| ✅ | Native Windows executable (static recompilation, no interpreted code) |
| ✅ | Native VDP1 / VDP2 / sound / CD, Vulkan renderer |
| ✅ | 16:9 widescreen for fights, menus and title |
| ✅ | PC Options inside the game's menu |
| ✅ | Spanish, French, German and Italian from the official XBLA texts |
| ✅ | Vector HD fonts with proportional text |
| ✅ | HD stage backgrounds |
| ✅ | Disc imported once, checked by fingerprint |
| ✅ | SEGA SATURN ↔ HD Remaster switch (F9) |
| 🚧 | HD characters, enemies and effects |
| 🚧 | HD dialogue portraits, redrawn from the official artwork |
| 🚧 | HD interface (HUD) and menus |
| ✅ | Remastered opening animation |
| ✅ | Launcher that installs the game from your own disc, so no game data is ever distributed |
| ✅ | Signed updates for the game and the HD pack |
| ✅ | Linux and Steam Deck builds (macOS experimental) |
| ✅ | Public release (v0.1.0) |

---

## News

**16-11-2026 — v0.1.0, the first public release**
- **Download it** for Windows, Linux / Steam Deck and macOS (experimental) from [Releases](https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest).
- **Launcher** that checks your disc and downloads the **free HD pack**: HD backgrounds, portraits, dialogue faces,
  fonts, logo and the **HD intro**.
- **Standard resolutions** up to 3840×2160, 16:9 or 16:10 (Steam Deck).
- HD characters, enemies and effects will arrive in an update of the HD pack.

**15-11-2026 — The project is announced**
- **The whole game runs natively** on Windows, without an emulator and without interpreted code.
- **Widescreen, five languages, vector fonts and HD backgrounds** are already in.
- **One-time disc import**: after the first start the game no longer needs the disc.
- **F9 switches** between the SEGA SATURN picture and the HD Remaster at any moment.

---

## FAQ

**Can I download it?**
Yes: v0.1.0 is out. Get it from [Releases](https://github.com/faligame/Guardian-Heroes-HD-Remaster/releases/latest).

**Will I need the original game?**
Yes. You will need your own legal copy of *Guardian Heroes* for Sega Saturn (North American release). Game data will
never be distributed.

**Is it an emulator?**
No. The game code runs natively on your PC after being recompiled from the original Saturn program.

**Do I need a Saturn BIOS?**
No.

**Is the source code available?**
Not for now.

---

## Credits

| Project | Author | Used for | License |
|---|---|---|---|
| [SDL3](https://libsdl.org) | Sam Lantinga and contributors | Window, input and audio | zlib |
| [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers) | Khronos Group | Vulkan renderer | Apache-2.0 / MIT |
| [SteamGridDB](https://www.steamgriddb.com) | Community | Source of the HD title logo | — |
| [OpenModelDB](https://openmodeldb.info) | Community model authors | AI upscaling models used to remaster the art | Per model |

HD Remaster and project: **faligame**.

---

## Legal notice

This is a non-commercial fan project and is not affiliated with, endorsed or sponsored by SEGA or Treasure.
*Guardian Heroes* is a trademark of SEGA. All game content belongs to its respective owners.
This repository does not and will never contain game files, BIOS or copyrighted game assets.
