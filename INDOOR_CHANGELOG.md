# INDOOR changelog

What this fork (`bomb2777/OpenSWOS-Indoor`, branch `indoor`) has added to OpenSWOS, newest
first. All of it applies only to a friendly played with INDOOR switched on; with it off, the
game is upstream's. How it works in detail: [docs/INDOOR.md](docs/INDOOR.md).

## 2026-12-18 (v1.1.0)

- **The booking no longer hangs the match:** a player being shown a card was pushed back behind
  the ball by the free-kick placement (2026-12-01) instead of walking to the referee, and the
  referee waited for ever. He walks to the referee again.
- **Its own folder:** settings, saves and the game data are in `Documents\OpenSWOS-Indoor` now
  (Linux `~/.openswos-indoor`), no longer in OpenSWOS's `Documents\SWOS` -- so OpenSWOS-Indoor
  installs beside OpenSWOS or SWOS United. Nothing is taken over: run OpenSWOS Setup once more and
  log in once more.
- Brought up to date with OpenSWOS (netplay delay and rollback fixes, menus, sound, World
  2026-27's cups, Moon Soccer). Older builds can't play online against this one (compat 1029).

## 2026-12-05

- The game finds the server by its name (bombaj.swosunited.com) instead of its address, so a
  future move of the server needs no new version.

## 2026-12-02

- **Online needs a swosunited.com account:** the server now lets in only players logged in
  with their swosunited.com account (it checks this itself). REMEMBER LOGIN keeps working for
  30 days, then the password is asked once again.
- **New server address** (77.216.144.11).

## 2026-12-01

- **INDOOR is the default:** the FRIENDLY screen starts on LINOLEUM, and an online lobby starts
  in the hall (LINOLEUM, 5 FROM 5) -- OFF / another pitch type still one click away.
- **Remember login:** with REMEMBER LOGIN on, the game keeps a login key from swosunited.com
  (never the password), so the next LOGIN needs no password. If the key expires (a login
  somewhere else), the game asks for the password again.
- **Free kicks:** near a goal (in front of the box or beside it) always a two-man wall; any other
  free kick, the defending team goes behind the ball, at most into its own half, keeping the
  order of its tactic.
- **New floors:** ASPHALT (dark and a bit dirty; plays like a frozen pitch: fast and slippery)
  and ARTIFICIAL GRASS (green with mowing stripes; plays like a normal pitch) beside LINOLEUM
  (hard) -- on the FRIENDLY screen's INDOOR row and the lobby's PITCH TYPE.
- **HALFWAY LINE RULE: ON / OFF** is its own row now (FRIENDLY: under INDOOR; the lobby: the
  host's SWITCHES), for every floor -- no more "NO HALF" floors.
- **The hall:** the stands are a row and two columns slimmer; the camera stops where they end.
  The side stands have their own fans, turned towards the court.
- Brought up to date with OpenSWOS (its national coach and World 2026-27 fixes). Older builds
  can't play online against this one (compat 1025).

## 2026-11-28

- **INDOOR MATCH MAKING:** the server's game list shows RANKED for a ranked game (instead of
  always FRIENDLY), and the screen has its own title.
- More logging of the connection to the server (SWOS.log `[mm]` lines, the server's journal),
  to find out why the connection is sometimes lost.

## 2026-11-27

- **Ranked matches (OOO Indoor):** MULTIPLAYER now logs in with your swosunited.com account
  (username + password). When opening a game, choose RANKED (OOO INDOOR): played in the hall
  (PITCH TYPE LINOLEUM), and after each match both games send the result to the OOO Indoor
  ranking on swosunited.com. Rematches are further legs of the same session; leaving the lobby
  closes it, and the site scores it within five minutes. Older builds can't play online against
  this one (compat 1024).
- **Multiplayer has its own server now:** MULTIPLAYER opens the online flow (name, player
  list, lobby) as in OpenSWOS, against the INDOOR server (87.229.115.28). No IP addresses
  to swap any more.

## 2026-11-25

- Brought up to date with OpenSWOS again (World 2026-27's national kits and shirt numbers,
  Serbia's flag, career and national-coach fixes). Online compatibility unchanged (compat 1023).

## 2026-11-24

- **Time penalty over half time:** a red or second yellow shortly before the break goes on
  into the second half; the player sits by his own bench and comes back after five minutes.
- **Multiplayer:** a PASTE button beside HOST ADDRESS takes the IP from the clipboard.
- **After the glass:** a pass that comes off the boards no longer keeps its old receiver;
  the player nearest the ball is picked, as for a loose ball.
- **Keeper's ball:** two players come back to the sides of the own penalty area for a short
  ball out of the keeper's hands.
- **Kick-off:** one player at the spot, his team-mate behind him; the kick-off may go
  backwards; the other team stands further away.
- Brought up to date with OpenSWOS (its kit colours, CALL BENCH, the online shoot-out and
  the rest of its changes). Older builds can't play online against this one (compat 1023).

## 2026-11-21

- **Referee:** a booking close to the right glass no longer hangs the game (the booking now
  takes place on the other side of the foul).
- **Time penalty:** a player sitting out who is swapped with one on the court in the bench
  menu comes back after his five minutes again.
- "LINOLEUM NO HALF" is now "LINOL. NO HALF", so it fits the lobby's button.
- **The glass** (PC) is lighter: you see more of the court through it, especially behind the
  bottom wall.
- **The ball is yellow** indoors, as in futsal.
- **The goals are red and white:** crossbar and posts in bands.
- **Your own tactics:** EDIT TACTICS on the PLAY MATCH screen works indoors. Make USER A-F
  for five players on the court and save them as .ITC files; online the other player gets
  your tactic too.
- **A sixth tactic, 1-1-3:** three forwards; the two on the wings drop back to midfield when
  defending.
- **The little pitch and the tactic editor's pitch** look like the court: no 5 m box, the
  penalty area in the hall's size.
- Older builds can't play online against this one (compat 1016).

## 2026-11-20

- **MULTIPLAYER menu:** a YOUR IP row shows the address your friend has to type (asked of a
  public STUN server); choosing it copies it. HOST and JOIN are two buttons now.
- **Goals:** a ball that went in near a post no longer bounces back out of the net's corner.
- **Tactics:** forwards stand at the box from halfway on (2-1-2's right at the goal in the
  last third); 1-3-1's wingers drop back beside the defender and push up behind the forward;
  1-2-2 is a reversed triangle (midfielders wide, forwards inside them); at a free kick in
  the opponents' half, 2-1-2's and 1-2-2's forwards go out to the sides.
  Older builds can't play online against this one (compat 1014).
- **The hall:** the players leave at half time and full time through a door in the right side
  stand and disappear (they used to stand in the crowd). The top goal shows the parquet
  behind its net, and the bottom penalty area stands out behind the glass.

## 2026-11-19

- **LINOLEUM NO HALF:** the keeper may throw or kick over the halfway line. The FRIENDLY
  screen's INDOOR row cycles OFF, LINOLEUM, LINOLEUM NO HALF; online the host picks it on
  PITCH TYPE.
- **Menu music:** the main menu always plays the game's own music; the hall's music plays on
  the FRIENDLY screen with a floor set, and in the lobby on both sides when the host picks
  the hall. No more flicker when the music changes.
- **Online fix:** a rematch after an indoor match could go out of step at once ("THE TWO
  GAMES WENT OUT OF STEP").
- Older builds can't play online against this one (compat 1012).

## 2026-11-18

- Brought up to date with OpenSWOS again (its long benches for World 2026-27, stoppage time,
  the arcade mod and the rest of its changes).
  - Indoors there is no long bench and no stoppage time: the hall keeps its own bench and its
    2 x 20 clock.
  - The marker on the glass is no longer in the in-match replay on the PC (whole-match replays
    still show it).
  - Older builds can't play online against this one (compat 1011).

## 2026-11-10

- Brought up to date with OpenSWOS (its AMIGA 60FPS and MOON SOCCER gameplay styles and the
  rest of its changes).
  - Older builds can't play online against this one (compat 1008).
  - An indoor replay saved by an older build plays outdoors.

## 2026-11-09

- **New indoor tactics, made for the court:**
  - Each tactic starts from a balanced shape (defence, midfield, attack; left, centre, right).
  - The team moves with the ball as a block.
  - In the own half the players near a ball on the wing close up around it; going forward
    the team stays wide.
  - With the ball at the opponents' goal the defenders push up to the halfway line.
  - Attacking wide: from the ball on the halfway line forward, the players spread across the
    court and keep more room between them; in defence the shape stays compact.
  - Online: with LINOLEUM picked in the lobby, the TACTICS screen there shows the indoor
    tactics and the six who start, and the line-up arranged there is the one played.
  - Older builds can't play online against this one (compat 1007).

## 2026-11-04

- **Online play (PC):**
  - MULTIPLAYER on the main menu connects two players directly by IP address.
  - In the lobby the host picks LINOLEUM on PITCH TYPE (after RANDOM) to play the match
    indoors. This sets SUBSTITUTES to 5 FROM 5.
  - Only builds of this fork play each other. Official OpenSWOS builds are refused.
- **The court is teal** (`#118888`, the penalty areas and centre circle `#33AAAA`). With the
  blue court, blue kits were hard to see; teal stands out from every kit colour. The little
  pitch on the PLAY MATCH screen is a green and blue checkerboard to match.
- **No red blink on a post or the bar** any more; hitting the woodwork only makes its sound.
- **The side glass is half as wide** (5 px instead of 10).
- **Fixed:** after a goal's replay the bottom glass could turn solid white (PC).
- **The glass marker** is now the SWIS ring and cross (replacing the white flash):
  - It appears on every touch of the glass. Only hard hits make a thud.
  - On the end walls it sits at the ball's height.
  - On the side walls it sits on the white side line.
- **Indoor menu music (PC):** while INDOOR shows LINOLEUM on the FRIENDLY screen, the menus
  play the hall's own drum & bass track. OFF brings back the normal menu music.
- README: a block of its own for the fork, with a screenshot of an indoor match.

## 2026-11-03

- **Futsal-style substitutions:**
  - The bench can substitute while a keeper holds the ball, with no limit.
  - A substituted player may come back on.
  - Never the keeper holding the ball.
- **A hard hit on the glass** lights it up with a thud (later replaced by the marker).
- **Replays show the glass.** A saved `.SRP` of an indoor match plays back in the hall.
- **The wall stands on the line from the ball to the goal** for every free kick.
- **Defenders stand wider and higher** in 2-2-1, 2-1-2, 1-2-2 and 1-3-1. At restarts the two
  defenders take the full backs' places.
- **The line-up by side and strength:**
  - A clearly better forward on the bench takes a midfielder's place (e.g. Croatia: Suker for
    Prosinecki).
  - Each line's players stand on their own side: right backs and right wingers on the right,
    and so on.
- **The bench during play** shows the coach and four players, on the PC as on the Amiga.
- **The mini court on PLAY MATCH** has no corner arcs and no penalty-area arcs.
- **Amiga:**
  - The glass is a checkerboard baked into the hall's map, so it costs no time per frame.
  - The players, the ball and the referee behind the bottom wall are greyed.
  - The bench figures show as on the PC.

## 2026-11-02

- **Six a side** (a keeper and five) on a bigger court, 318 x 482.
- **Five indoor tactics: 2-2-1, 2-1-2, 1-2-2, 3-1-1, 1-3-1.** The players stand further apart
  than at first.
- **The best six start:** for the team's tactic, each place is filled with the most valuable
  player of that position. The pre-match screen lists the six.
- **Clock 2 x 20 minutes**, in the real time the GAME LENGTH option gives 2 x 45.
- **The keeper's throw** must not cross the halfway line untouched: if it does, the other side
  gets a free kick on the halfway line.
- **A red card is a 5-minute time penalty:**
  - The player sits out by his dugout with a small red card over him, then comes back on.
  - His side plays one short meanwhile.
- **A wall of two** at free kicks.
- **The ball:**
  - It rolls further.
  - It keeps most of its speed off the glass.
  - It bounces off the glass after a whistle too.
- **The players are held inside the glass**, during stoppages as well.
- **The hall:**
  - Stands along both sides and behind the goals, with animated fans.
  - Two dugouts beside the court on the left.
  - The camera stays inside the hall.
- **The glass:**
  - Grey and see-through, along the sides and at both ends in perspective (80 px high).
  - Clear holes where the goals stand.
  - The top wall is behind the players, the bottom wall in front of them.
- **Court markings:** lighter penalty areas and centre circle inside white lines.
- **The mini court on PLAY MATCH** is drawn as the court.
- **Players walk on** from the court's edge, not through the stand.

## 2026-11-01

- **Indoor tactics** (first four, later five) and their own buttons on the line-up screen;
  no EDIT TACTICS indoors.
- **The court and its glass walls:**
  - The ball never goes out of play. It comes back off the glass.
  - Only a goal crosses a goal line.
- **The hall's floor**, LINOLEUM, drawn from the SWIS hall, with the crowd behind the goals
  and the top goal drawn in.
- **Switching INDOOR on sets SUBSTITUTES to 5 FROM 5.** Injured players are kept off the
  indoor bench.

## 2026-10-31

- **The INDOOR row on the FRIENDLY screen** (OFF / LINOLEUM), on the PC and the Amiga:
  - While it shows a floor, PITCH TYPE follows the floor.
  - It never applies to competitions, career, training, arcade or online matches.
- **Five a side in the match** (first version), with a big bench. The line-up screen and the
  substitutions are changed to match.

## Not yet

- **More floors:**
  - Wood (HARD).
  - Stone (FROZEN).
  - Beach sand (MUDDY).
- **The menu music on the Amiga.**
