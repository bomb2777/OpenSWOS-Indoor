# OpenSWOS-Indoor: install and play online

A short guide for players. OpenSWOS-Indoor is OpenSWOS with INDOOR (six a side in a hall); the
game itself installs exactly as OpenSWOS does.

## 1. Download

Get the latest release from this fork's **Releases** page on GitHub
([github.com/bomb2777/OpenSWOS-Indoor/releases/latest](https://github.com/bomb2777/OpenSWOS-Indoor/releases/latest)), for Windows 10 or later.

Windows may warn about an unknown publisher ("Windows protected your PC"): click **More info**,
then **Run anyway**. The builds are not signed.

## 2. Install and make the game data

OpenSWOS-Indoor needs **your own copy of *Sensible World of Soccer 96/97*** (the PC version from
GOG is the easiest; the Amiga disks or SWOS 2020 work too). The game's graphics, music and teams
are not included: **OpenSWOS Setup** makes them from your copy, once.

Follow OpenSWOS's step-by-step guide with pictures: [INSTALL.md](../INSTALL.md). Everything there
applies to this fork as it is.

## 3. Play indoors

- **Offline:** MAIN MENU → FRIENDLY. The INDOOR row is already on **LINOLEUM**; click it for
  ASPHALT (fast, slippery) or ARTIFICIAL GRASS (like a normal pitch), or OFF for an outdoor
  friendly. **HALFWAY LINE RULE** below it: ON, a keeper's throw over the halfway line is a free
  kick to the other side; OFF, it is allowed. Online the host sets it under SWITCHES in the lobby.
- **Your own tactics:** EDIT TACTICS on the PLAY MATCH screen, slots USER A-F.

## 4. Play online

1. **An account on [swos.swosunited.com](https://swos.swosunited.com)** -- required for online
   play. Register there first.
2. **MULTIPLAYER** → type your swosunited **username** and **password** → LOGIN.
   - With **REMEMBER LOGIN** on, the game keeps a login key (never your password), so next time
     LOGIN works without typing the password. If you log in somewhere else, the key expires and
     the game asks for the password again.
3. **OPEN** a game and choose:
   - **FRIENDLY** -- just a match;
   - **RANKED (OOO INDOOR)** -- counts in the OOO Indoor ranking on swosunited.com. Ranked games
     are played in the hall (PITCH TYPE LINOLEUM).
   The game list shows FRIENDLY or RANKED next to each open game. Or click a waiting player's game
   to join it.
4. **In the lobby** the host sets the rules (PITCH TYPE starts on LINOLEUM), both pick teams and
   press READY, the host presses START.
5. **After a ranked match** both games send the result; the chat says when it is counted.
   Rematches are further legs of the same session; when you leave the lobby the session is
   closed, and the site scores it within five minutes.

Both players need the **same version** of OpenSWOS-Indoor to see each other online.

## Problems

- **Login fails:** check username and password on swosunited.com. "LOG IN WITH YOUR
  SWOSUNITED.COM ACCOUNT" means the server let in no game without a real account log-in -- an
  old version, or a log-in that did not go through. "THE SERVER TAKES NO RANKING
  REQUESTS" means the server is being updated -- try again later.
- **Lost the server:** please send `SWOS.log` from your game folder (Documents\SWOS on Windows)
  with the time it happened.
- Bugs in INDOOR: this fork's GitHub issues.
