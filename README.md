<p align="center"><img src="docs/images/openswos-logo.png" alt="OpenSWOS" width="420"></p>

# OpenSWOS-Indoor

> **A fork of [OpenSWOS](https://github.com/benbaker76/OpenSWOS) by Ben Baker** -- *Sensible World
> of Soccer* rebuilt in C from the original Amiga game. OpenSWOS-Indoor adds **INDOOR**:
> six-a-side football in a hall with glass walls, played offline or online, with its own server
> and the **OOO Indoor ranking** on [swos.swosunited.com](https://swos.swosunited.com).
> Everything that is not INDOOR is OpenSWOS, brought up to date with it regularly.

INDOOR is inspired by the indoor mode of *FIFA: Road to World Cup 98* and by *Sensible World of
Soccer 96/97*.

<p align="center"><b><a href="https://github.com/bomb2777/OpenSWOS-Indoor/releases/latest">Download the latest release</a></b></p>

<p align="center"><img src="docs/images/screenshots/indoor_linoleum_1.png" alt="An indoor match on linoleum" width="640"></p>

## What INDOOR is

- **Six a side in a hall.** The ball never goes out: it comes off the glass. Goals, fouls, the
  keeper's throw over the halfway line and half time are the only stoppages. 2 x 20 minutes.
- **Three floors**, each playing like a SWOS pitch type:
  - **LINOLEUM** -- teal, fast and bouncy (hard);
  - **ASPHALT** -- dark grey and a bit dirty, slippery (frozen);
  - **ARTIFICIAL GRASS** -- green with mowing stripes (normal).
- **HALFWAY LINE RULE** on or off: with it on, a keeper's throw over the halfway line is a free
  kick to the other side.
- **The hall's rules:** a red card is a 5-minute time penalty (the player comes back); substitutions
  while the keeper holds the ball, as many as you like; a two-man wall at free kicks near goal.
- **Six indoor tactics** (2-2-1, 2-1-2, 1-2-2, 3-1-1, 1-3-1, 1-1-3) and **six of your own**
  (USER A-F) in the tactic editor, saved as `.ITC` files.
- **Stands on all sides**, the glass walls in front of them, a ring and a cross where the ball
  hits the glass, red and white goals, a yellow ball, the hall's own menu music (PC).
- **Online:** log in with your swosunited.com account, play FRIENDLY or **RANKED (OOO INDOOR)**;
  both games send the result to the ranking.
- Releases for **Windows**; Linux, macOS and the Amiga 1200 build from the source. The hall is
  laid out for 4:3 (no widescreen).

What changed in each version: [INDOOR_CHANGELOG.md](INDOOR_CHANGELOG.md).

## Screenshots

| | |
|---|---|
| ![The FRIENDLY screen](docs/images/screenshots/indoor_friendly.png) | ![PLAY MATCH](docs/images/screenshots/indoor_playmatch.png) |
| FRIENDLY: the floor and the halfway line rule | PLAY MATCH: the six starters, the indoor tactics and USER A-F |
| ![The tactic editor](docs/images/screenshots/indoor_tactics.png) | ![Asphalt](docs/images/screenshots/indoor_asphalt.png) |
| Your own tactics: the editor on the court | ASPHALT |
| ![Artificial grass](docs/images/screenshots/indoor_turf.png) | ![Linoleum, a substitution](docs/images/screenshots/indoor_linoleum_2.png) |
| ARTIFICIAL GRASS | LINOLEUM: a substitution while the keeper holds the ball |
| ![Linoleum](docs/images/screenshots/indoor_01.png) | |
| LINOLEUM, the stands behind the glass | |

## Install (Windows)

1. **Download** the Windows package of the latest release from the
   **[latest release page](https://github.com/bomb2777/OpenSWOS-Indoor/releases/latest)**
   (under *Assets*) and unpack it to a folder of your choice.
2. **Have your own copy of *Sensible World of Soccer 96/97*.** The game's graphics, music and
   teams are not included. The PC version from
   [GOG](https://www.gog.com/en/game/sensible_world_of_soccer_9697) is the easiest; the Amiga
   disks or SWOS 2020 work too.
3. **Make the game data:** start **OpenSWOS Setup** (`openswos-setup.exe`) from the folder,
   point it to your copy of SWOS and let it run. It makes the data once, from your copy, and
   downloads nothing. The step-by-step guide with pictures: [INSTALL.md](INSTALL.md).
4. **Start the game** with `SWOS.exe`. If Windows warns about an unknown publisher ("Windows
   protected your PC"), click **More info**, then **Run anyway**: the builds are not signed.

Windows 10 or later. Your saves, settings and the game data live in `Documents\OpenSWOS-Indoor`
(since v1.1.0: before, `Documents\SWOS`, OpenSWOS's own) and survive an update: unpack a new
release over the old folder (or into a new one). OpenSWOS-Indoor shares nothing with OpenSWOS or
SWOS United, so they can be installed side by side.

## Play

- **Offline:** MAIN MENU -> **FRIENDLY**. INDOOR is already on **LINOLEUM**; click it for
  ASPHALT, ARTIFICIAL GRASS or OFF (an outdoor friendly). **HALFWAY LINE RULE** below it.
  Pick your teams, then on **PLAY MATCH** choose a tactic or edit your own (**EDIT TACTICS**,
  USER A-F).
- **Online:**
  1. Create an account on **[swos.swosunited.com](https://swos.swosunited.com)** (required for
     online play).
  2. **MULTIPLAYER** -> your swosunited **username** and **password** -> LOGIN. With **REMEMBER
     LOGIN** on, the next login needs no password (the game keeps a login key, never the
     password).
  3. **OPEN** a game -- **FRIENDLY** or **RANKED (OOO INDOOR)** -- or join a waiting player's
     game from the list.
  4. In the **lobby** the host sets the rules (the floor under PITCH TYPE, HALFWAY LINE RULE, game
     length, substitutes); both pick a team and press READY; the host presses START.
  5. A **ranked** match is reported to the OOO Indoor ranking by both games; the chat says when
     it counts. Rematches are further legs; leaving the lobby closes the session.

Both players need the **same version** to see each other online.

More on installing and playing online: [docs/INDOOR_INSTALL.md](docs/INDOOR_INSTALL.md).

## Found a bug?

Please open an issue in this repository, and attach `SWOS.log` from `Documents\OpenSWOS-Indoor` -- for
anything online, with the time it happened.

## For developers

- Branch **`indoor`** is this fork's work; `main` mirrors OpenSWOS's.
- How INDOOR works, phase by phase, and its tests: [docs/INDOOR.md](docs/INDOOR.md). The
  project's build and conventions are OpenSWOS's: [.claude/CLAUDE.md](.claude/CLAUDE.md),
  [docs/INDEX.md](docs/INDEX.md).
- The fork's online server is OpenSWOS's matchmaker with a ranking desk
  (`third_party/matchmaker`), built with `scripts/build_openswos_indoor_server.sh <version>`.

## License

Copyright (C) 2025-2026 Ben Baker and the OpenSWOS contributors; the INDOOR additions
Copyright (C) 2026 the OpenSWOS-Indoor contributors.

This is free software: you can redistribute it and/or modify it under the terms of the
**GNU General Public License, version 3 or (at your option) any later version**
(GPL-3.0-or-later). See [LICENSE](LICENSE). Anyone who distributes a build, changed or not,
must make its complete source code available under the same license.

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even
the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

The license does **not** cover:

- ***Sensible World of Soccer* itself.** The game and its graphics, sound, music, data files and
  code are © Sensible Software and their current rights holders, and nothing here grants any
  right to them. This is a fan project, not affiliated with Sensible Software or its current
  rights holders, nor with OpenSWOS's own releases.
- **Third-party code in `third_party/`**, which keeps its own license (see each folder):
  GGPO-X, ENet, miniz, SimpleMatchmaker, opl_models, qrcodegen, pl_mpeg and C4ppy77's
  pitch-weather (MIT), Opal (public domain), dr_mp3 (public domain or MIT-0), Monocypher
  (BSD-2-Clause or CC0), and Tile Map Editor's runtime.

## Credits

**OpenSWOS-Indoor** -- bomb2777, with testing and feedback from Pelorojo and ElMichaJ, and the
OOO rankings by [SWOS United](https://swos.swosunited.com).

**OpenSWOS** -- everything this fork stands on: [Ben Baker](https://github.com/benbaker76) and the
OpenSWOS contributors. If you enjoy the game, please consider supporting OpenSWOS:
[Patreon](https://patreon.com/Baker76), [Ko-fi](https://ko-fi.com/benbaker76),
[GitHub Sponsors](https://github.com/sponsors/benbaker76).

```
Sensible World of Soccer

Developer                      Sensible Software
Publisher                      Renegade
Producer                       Graeme Boxall
Programmer / Coder             Chris Chapman
Graphics                       Jon Hare, Stoo Cambridge
Music & Sound                  Alex Joseph, Graham King, Jason Page,
                               Jon Hare, Richard Joseph

OpenSWOS

Project Manager                benbaker76
Port to C                      benbaker76
Reverse Engineering            benbaker76 (Amiga) / zkz (DOS)
AGA                            benbaker76
SWOS 2026-27 Mod               Aminta
Multiplayer (GGPO-X)           thd79
Server Help                    Redhair
Test Lead                      Playaveli
Beta Testers                   Brummie, crom1, ElMichaJ, Elsheimy, EMPI,
                               gatifun, Mladen, Mózg, petarku, Predicador,
                               Rebel, Redhair, starwindz, thd79, umtytm,
                               Yashalkok
Donators                       benbaker76, Playaveli, starwindz, Petarku,
                               gatifun, burellapaolo, az0man0,
                               Cartoplotus68, JoSon, aliko

SWOS United

Project Manager                Playaveli
Engineering Lead               benbaker76
SWOS 2020 Lead Developer       starwindz
Multiplayer (GGPO-X)           thd79
Webmaster                      ElMichaJ
Manic SWOS Preacher            Redhair
```

- **Ben Baker** ([github.com/benbaker76](https://github.com/benbaker76)) -- reverse-engineered
  the SWOS Amiga 68k assembly in **[SWOS-RE](https://github.com/benbaker76/SWOS-RE)**, which the C
  port grew out of, and author of the port.
- **Zlatko Karakaš** ([github.com/zlatkok](https://github.com/zlatkok/)) -- reverse-engineered the
  original DOS version.
- **Richard Joseph** -- RJP1 audio engine.
- **gabomdq** & contributors -- SDL_GameControllerDB.
