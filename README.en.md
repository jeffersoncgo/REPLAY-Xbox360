<h1 align="center"><img src="docs/img/marca/replay.png" alt="REPLAY" width="380"></h1>

<p align="center"><b>All your games on one screen.</b></p>

<p align="center">A home screen for modded Xbox 360 consoles (RGH or JTAG). It sorts your games by console, shows cover, video and description, opens each game in the right emulator and has its own store. All with the controller.</p>

<p align="center"><img src="docs/img/telas/sistemas-megadrive.jpg" alt="REPLAY systems screen" width="100%"></p>

<!-- versao -->
**Current version: 0.3.79** (build 101) · 37 emulators · 2027-01-02
<!-- /versao -->

[Português](README.md) · English · Site: **[replay.jcgweb.com.br](https://replay.jcgweb.com.br)**

<p align="center"><a href="https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn"><img src="docs/img/icones/whatsapp.svg" width="20" height="20" alt="" align="top"> <b>WhatsApp group</b></a> &nbsp;·&nbsp; <a href="https://t.me/+LmuCqUzmQmdkNzQx"><img src="docs/img/icones/telegram.svg" width="20" height="20" alt="" align="top"> <b>Telegram group</b></a></p>

This is the official REPLAY repository, kept by its author, [jeffersoncgo](https://github.com/jeffersoncgo). It holds the programs ready for the console, sent by REPLAY Studio at every public release. The source code is not in this repository.

REPLAY's screens are in Brazilian Portuguese, so the pictures below show Portuguese text.

## Contents

- [What it is](#what-it-is)
- [Screens](#screens)
- [Games running](#games-running)
- [What it does](#what-it-does)
- [Emulators](#emulators)
- [Measured on the console](#measured-on-the-console)
- [Install](#install)
- [Questions](#questions)
- [What is in this repository](#what-is-in-this-repository)
- [Authorship and credits](#authorship-and-credits)
- [Licences](#licences)

## What it is

REPLAY is a home screen (launcher) for the Xbox 360 with RGH or JTAG. You turn the console on and find your games sorted by console, each with cover, logo, video and description. Pick a game and it opens in the right emulator, in the original aspect ratio.

The emulators are REPLAY's own programs: each one joins an emulation core to REPLAY's player, which takes care of video, sound, controller, saves, save states and the in-game menu. The PlayStation, Nintendo 64, Saturn and PSP ones draw with the Xbox 360's graphics chip.

REPLAY is free and non-commercial. No game and no console BIOS comes with it.

## Screens

Every picture was captured on a real Xbox 360.

<table>
<tr>
<td width="50%"><img src="docs/img/telas/lista-jogos-super-nintendo.jpg" alt="Game list"><br><b>Game list.</b> Stop on a game and its cover appears and its video starts playing on the console's TV. Below are description, release, genre and developer.</td>
<td width="50%"><img src="docs/img/telas/lista-jogos-psp.jpg" alt="PSP game list"><br><b>One console, one look.</b> Each system has its own frame: a PSP game plays on the PSP's screen, a Mega Drive game on a tube TV.</td>
</tr>
<tr>
<td><img src="docs/img/telas/jogo-mega-drive.jpg" alt="Mega Drive game running"><br><b>Playing.</b> The game opens straight in the right emulator, in the original aspect ratio.</td>
<td><img src="docs/img/telas/jogo-psp.jpg" alt="PSP game running"><br><b>PSP on the Xbox 360.</b> The PSP emulator is REPLAY's own port and translates the game's code for the Xbox's processor. Here, God of War: Chains of Olympus.</td>
</tr>
<tr>
<td><img src="docs/img/telas/menu-do-jogo.jpg" alt="In-game menu"><br><b>In-game menu.</b> BACK + START pauses and opens the menu: save and load state, restart, aspect ratio, picture filter, buttons and the emulator's options.</td>
<td><img src="docs/img/telas/sobre-do-emulador.jpg" alt="About page of an emulator"><br><b>About.</b> Each emulator shows who made it and which work it is based on.</td>
</tr>
<tr>
<td><img src="docs/img/telas/menu-principal.jpg" alt="Main menu"><br><b>Menu.</b> START opens everything in one place: settings, cover and video search, Downloads, account, file manager and restart.</td>
<td><img src="docs/img/telas/downloads-emuladores.jpg" alt="Downloads: emulators"><br><b>Downloads: emulators.</b> Each emulator is an item. You install only the ones you will use, and REPLAY stays light.</td>
</tr>
<tr>
<td><img src="docs/img/telas/downloads-emulador-pagina.jpg" alt="Page of an item"><br><b>Page of an item.</b> Version, size, licence, the project it is based on and what changed in the last version. Install, update and remove are here.</td>
<td><img src="docs/img/telas/downloads-descansos-de-tela.jpg" alt="Screen savers"><br><b>Screen savers.</b> They are in Downloads, and the list grows over time. You can preview one before installing.</td>
</tr>
<tr>
<td><img src="docs/img/telas/descanso-corrida-noturna.jpg" alt="Screen saver running"><br><b>Screen saver running.</b> Corrida Noturna, with time and date. It starts by itself after a while without touching the controller.</td>
<td><img src="docs/img/telas/gerenciador-de-arquivos.jpg" alt="File manager"><br><b>File manager.</b> Shows the disks with their free space and lets you open, move and delete files without leaving REPLAY.</td>
</tr>
</table>

## Games running

Captured on the console, with REPLAY's emulators. Games do not come with REPLAY: each person uses their own.

<table>
<tr>
<td width="33%"><img src="docs/img/jogos/psp-god-of-war-chains-of-olympus.jpg" alt="God of War: Chains of Olympus"><br><b>God of War: Chains of Olympus</b><br>PSP · PPSSPP</td>
<td width="33%"><img src="docs/img/jogos/n64-super-mario-64.jpg" alt="Super Mario 64"><br><b>Super Mario 64</b><br>Nintendo 64 · xbox64</td>
<td width="33%"><img src="docs/img/jogos/psx-crash-bandicoot-warped.jpg" alt="Crash Bandicoot: Warped"><br><b>Crash Bandicoot: Warped</b><br>PlayStation · PCSXR-360</td>
</tr>
<tr>
<td><img src="docs/img/jogos/snes-super-mario-world.jpg" alt="Super Mario World"><br><b>Super Mario World</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/megadrive-sonic-the-hedgehog-2.jpg" alt="Sonic the Hedgehog 2"><br><b>Sonic the Hedgehog 2</b><br>Mega Drive · Genesis Plus GX</td>
<td><img src="docs/img/jogos/saturn-mega-man-x4.jpg" alt="Mega Man X4"><br><b>Mega Man X4</b><br>Saturn · YabaSanshiro</td>
</tr>
<tr>
<td><img src="docs/img/jogos/n64-mario-kart-64.jpg" alt="Mario Kart 64"><br><b>Mario Kart 64</b><br>Nintendo 64 · xbox64</td>
<td><img src="docs/img/jogos/psp-burnout-legends.jpg" alt="Burnout Legends"><br><b>Burnout Legends</b><br>PSP · PPSSPP</td>
<td><img src="docs/img/jogos/psx-street-fighter-alpha-3.jpg" alt="Street Fighter Alpha 3"><br><b>Street Fighter Alpha 3</b><br>PlayStation · PCSXR-360</td>
</tr>
<tr>
<td><img src="docs/img/jogos/n64-zelda-ocarina-of-time.jpg" alt="The Legend of Zelda: Ocarina of Time"><br><b>The Legend of Zelda: Ocarina of Time</b><br>Nintendo 64 · xbox64</td>
<td><img src="docs/img/jogos/snes-donkey-kong-country.jpg" alt="Donkey Kong Country"><br><b>Donkey Kong Country</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/megadrive-streets-of-rage-2.jpg" alt="Streets of Rage 2"><br><b>Streets of Rage 2</b><br>Mega Drive · Genesis Plus GX</td>
</tr>
<tr>
<td><img src="docs/img/jogos/psp-tekken-6.jpg" alt="Tekken 6"><br><b>Tekken 6</b><br>PSP · PPSSPP</td>
<td><img src="docs/img/jogos/snes-zelda-a-link-to-the-past.jpg" alt="The Legend of Zelda: A Link to the Past"><br><b>The Legend of Zelda: A Link to the Past</b><br>Super Nintendo · Snes9x 2010</td>
<td><img src="docs/img/jogos/nes-super-mario-bros-3.jpg" alt="Super Mario Bros. 3"><br><b>Super Mario Bros. 3</b><br>NES · Nestopia</td>
</tr>
<tr>
<td><img src="docs/img/jogos/fbneo-contra.jpg" alt="Contra"><br><b>Contra</b><br>Arcade · FinalBurn Neo</td>
<td><img src="docs/img/jogos/gbc-zelda-links-awakening-dx.jpg" alt="The Legend of Zelda: Link's Awakening DX"><br><b>The Legend of Zelda: Link's Awakening DX</b><br>Game Boy Color · Gambatte</td>
<td><img src="docs/img/jogos/mame-ms-pac-man.jpg" alt="Ms. Pac-Man"><br><b>Ms. Pac-Man</b><br>Arcade · MAME 2003-Plus</td>
</tr>
</table>

## What it does

- **Reads your game folders.** Put the games in `Roms\megadrive`, `Roms\snes` and so on, on a hard disk or USB stick. REPLAY finds the folders, understands subfolders and tells you when new games arrive. Games somewhere else? Point each console at the folder you want.
- **Finds cover, logo, video and description.** It searches several sources by itself and checks each picture before using it. If you do not like the choice, the manual search shows the options from every source.
- **Opens each game in the right emulator.** Emulators made for REPLAY, from the Atari 2600 to the PSP. A console can have more than one, a lighter one and a more faithful one, and you choose which to use.
- **In-game menu.** Save states with a confirmation before overwriting, aspect ratio, picture filter, buttons, emulator options per game or for all games, and a statistics panel with fps and the time of each frame.
- **Downloads, with the controller.** Emulators, apps, mods and screen savers, in a queue with the progress of each item.
- **Search and collections.** Y searches every console at once, ignoring accents and capitals. Favourites, recently played, never played and genres become collections by themselves.
- **Xbox 360 games on the same shelf.** The Xbox 360's own games appear with the others, with cover and time played.
- **Painless updates.** REPLAY looks for new versions by itself. If an update fails to open three times in a row, it goes back to the previous version.
- **It can be the console's home screen.** The setting "Abrir o REPLAY ao ligar o Xbox" (open REPLAY when the Xbox turns on) does that, and it lives alongside Aurora.

## Emulators

The full list, with file, size and licence of each, is in [`emuladores/`](emuladores/README.md) (in Portuguese).

| Console | REPLAY's emulator is based on |
|---|---|
| PSP | PPSSPP, ported to the Xbox 360 by REPLAY |
| PlayStation | PCSXR-360 |
| Nintendo 64 | xbox64 (Wii64, with improvements from GLideN64) |
| Saturn | YabaSanshiro |
| Super Nintendo | Snes9x and Snes9x 2010 |
| Mega Drive, Master System, Game Gear, Sega CD | Genesis Plus GX |
| Sega 32X | PicoDrive |
| NES | Nestopia |
| Game Boy and Game Boy Color | Gambatte |
| Game Boy Advance | mGBA and VBA Next |
| Arcade | FinalBurn Neo, FBANext and MAME 2003-Plus |
| PC Engine, PC-FX, Atari Lynx, Neo Geo Pocket, Virtual Boy, WonderSwan | Beetle (Mednafen) |
| Amiga | PUAE |
| Atari 2600, Atari 800 and 5200 | Stella 2014 and Atari800 |
| Commodore 64, MSX, ZX Spectrum, Sharp X68000 | Frodo, blueMSX, Fuse and PX68k |
| 3DO | 3dox (Opera) |
| DOS, ScummVM, Doom, Quake, OutRun | DOSBox Pure, ScummVM, PrBoom, TyrQuake and Cannonball |

## Measured on the console

Numbers measured on a real Xbox 360, not on a PC. A 60 fps game has 16.7 ms to produce each frame; 6 ms means the console uses about a third of that time and has room to spare.

| Console | Game | Speed | Time per frame |
|---|---|---|---|
| PSP | God of War: Chains of Olympus | 60 fps | 10.4 ms |
| PlayStation | Crash Bandicoot: Warped | 60 fps | 11 ms |
| PlayStation | Alundra | 60 fps | 6.7 ms |
| Nintendo 64 | Super Mario 64 | 60 fps | 6.3 ms |
| Nintendo 64 | Mario Kart 64 | 60 fps | 7.5 ms |
| Nintendo 64 | Star Fox 64 | 60 fps | 10.4 ms |
| Saturn | Mega Man X4 | 60 fps | 6.8 ms |
| Saturn | Burning Rangers | 60 fps | 7.4 ms |
| Saturn | Radiant Silvergun | 60 fps | 7.9 ms |
| Saturn | Panzer Dragoon II Zwei | 60 fps | 9.5 ms |
| Arcade | OutRun | 60 fps | 12 ms |
| Amiga | Lotus Turbo Challenge 2 | 50 fps | 6.2 ms |
| Amiga | Speedball 2 | 50 fps | 5.4 ms |
| Amiga | Turrican | 50 fps | 6.5 ms |
| Amiga | Empire Soccer (Amiga 500) | 50 fps | 9.9 ms |

The Amiga games in the table are European (PAL) games, which run at 50 frames per second on the Amiga: 50 fps is their full speed, and each frame has 20 ms.

Average per console, all at 60 fps: Game Gear 1.2 ms · Game Boy 1.3 · Master System 1.5 · Game Boy Color 1.6 · Atari 2600 1.9 · PC Engine 3.5 · NES 5.5 · Mega Drive 5.5 · Super Nintendo 5.7 · Sega 32X 6.6 · Game Boy Advance 10.0.

Not everything runs at full speed. Heavy 3D arcade boards and Amiga 1200 games are still below it, and some PSP games show small picture or loading flaws. The measurements are from December 2026, on versions before the current one.

## Install

You need an Xbox 360 with RGH or JTAG and an internal or USB hard disk with room for the games.

1. **Download.** Use `Code > Download ZIP` on this page, or `git clone`. Inside there is a folder called `Replay`.
2. **Take the folder to the console.** Copy the `Replay` folder to a USB stick or USB hard disk and plug it into the Xbox 360, or send it over the network with an FTP program. Any place on the disk will do.
3. **Open REPLAY.** On the console, open the file `default.xex` inside the folder, from Aurora or from the file manager you already use.
4. **Install the emulators.** In `START > Downloads > Emuladores`, install the ones for the consoles you want to play. With no internet on the console, copy the files from [`emuladores/`](emuladores/) to `Replay\player\`.
5. **Bring your games.** Use your own, in a `Roms` folder with one subfolder per console.

To check what you downloaded, [`SHA256SUMS.txt`](SHA256SUMS.txt) has the SHA-256 of every file.

### Cover for Aurora

If you open REPLAY from Aurora, this cover makes it look like a game in your list. Download the picture and set it as REPLAY's cover in Aurora.

<a href="docs/img/aurora/replay-capa-aurora.jpg"><img src="docs/img/aurora/replay-capa-aurora.jpg" width="360" alt="REPLAY cover for Aurora"></a>

## Questions

**Is it free?** Yes. REPLAY is free and non-commercial.

**Does it work on any Xbox 360?** Only on a console modded with RGH or JTAG, which runs programs from outside the official store. On an unmodded console it does not open.

**Does it need the internet?** Not to play. The internet is used for the Downloads screen, to fetch covers and videos and to update REPLAY.

**Does it come with games?** No. No games and no console BIOS.

**Where can I ask questions?** In the REPLAY groups (in Portuguese): [WhatsApp](https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn) and [Telegram](https://t.me/+LmuCqUzmQmdkNzQx).

**Does it replace Aurora?** It does not have to. REPLAY opens like any program and can live alongside Aurora. If you want, the setting "Abrir o REPLAY ao ligar o Xbox" makes it the home screen.

**What happens to saves when an emulator is updated?** Nothing. Games, saves and settings stay as they are when an emulator is updated or removed.

## What is in this repository

| Folder or file | What it is |
|---|---|
| [`Replay/`](Replay/) | REPLAY, ready to copy to the console |
| [`emuladores/`](emuladores/) | Each of REPLAY's emulators, one `.xex` file per emulator |
| [`versao.json`](versao.json) | The released version and the list of emulators, with size and SHA-256 |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | The SHA-256 of every file in the two folders |
| `docs/` | The pictures of this page |

The two folders, `versao.json` and `SHA256SUMS.txt` are written by REPLAY Studio at every public release. The commit history and the tags (`v0.3.70-b82` and the ones after it) keep the date of each version.

## Authorship and credits

**REPLAY, made by [jeffersoncgo](https://github.com/jeffersoncgo).** Site: [replay.jcgweb.com.br](https://replay.jcgweb.com.br) · Contact: jefferson@jcgweb.com.br · Groups: [WhatsApp](https://chat.whatsapp.com/IZCbadrccLsJng9hiUmrIn) and [Telegram](https://t.me/+LmuCqUzmQmdkNzQx)

By the same author: Downloads (REPLAY's store), REPLAY Studio, the X360 Framework, the emulators' player, the Guide button plugin and the screen savers Aquário, Neve and Relógio.

This repository is where REPLAY comes from. If you found it somewhere else under another name or another author, compare the files with `SHA256SUMS.txt` and the dates with the history here.

REPLAY exists thanks to the work of many people:

- The emulation cores are from the [Libretro](https://www.libretro.com) project and from each emulator's project, listed in [`emuladores/`](emuladores/README.md).
- Except the PSP and ZX Spectrum ones, the cores come from the sources of [Salvia](https://github.com/danibiker/Salvia), by danibiker, who adapted them to the Xbox 360, with changes by REPLAY.
- The PSP emulator is based on [PPSSPP](https://www.ppsspp.org), by Henrik Rydgård and team.
- The default look is based on the [ARTFLIX](https://github.com/fagnerpc/Alekfull-ARTFLIX) theme, by Alekfull, made for RetroBat.
- The programs are built with xsdk, by Mena, with parts of libxenon and Xenia.
- Covers, videos and texts of the games come from ScreenScraper, TheGamesDB, IGDB and Libretro Thumbnails.

The full credits are in [`Replay/assets/credits.txt`](Replay/assets/credits.txt) (in Portuguese) and are shown inside REPLAY.

## Licences

REPLAY is free and non-commercial. Several of the works the emulators are based on forbid commercial use, so neither REPLAY nor its emulators may be sold.

Each emulator keeps the licence of the work it is based on: GPL, AGPL, LGPL, MPL or non-commercial use, as the table in [`emuladores/`](emuladores/README.md) says. The licence texts are in [`Replay/assets/licenses`](Replay/assets/licenses).

The source code of the parts covered by GPL, AGPL and LGPL, with REPLAY's changes, is given to anyone who asks through the contact above.

## Notice

REPLAY is an independent, free and non-commercial project. It has no connection with Microsoft or with the makers of the consoles mentioned. Xbox 360 and the names and logos of the consoles and games belong to their owners. The game pictures on this page only show the emulators working.
