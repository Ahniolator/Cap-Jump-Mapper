# Developing

How to run, test, build and release Capital Jump Planner. What the app does for players is in
the [README](../README.md); UI rules are in [UI_CONVENTIONS.md](UI_CONVENTIONS.md).

## Run and test

- **From source:** `.venv\Scripts\python.exe run.py`. User data then goes in the project's own
  `userdata` folder.
- **Tests:** `.venv\Scripts\python.exe -m unittest discover tests`. Test and screenshot runs make
  no network calls.

## Build

`build.bat` builds `dist\CapitalJumpPlanner.exe` from `CapitalJumpPlanner.spec`, which leaves out
Qt parts the app never uses. Close any running copy of the app first.

- The exe is one self-contained file of about 60 MB, with Python, Qt, numpy and the universe
  data inside. At start-up it unpacks itself (about 140 MB) to `%TEMP%\_MEIxxxxxx` and deletes
  that on exit. Start-up takes about 3 seconds.
- `CapitalJumpPlanner.exe --selftest` checks the packaged data, routing, SSL, Qt and the bundled
  changelog, and writes `selftest.log` to the user data folder. It makes no network calls.
- `CapitalJumpPlanner.exe --selftest-update <new exe>` tests the updater's file swap: it replaces
  the exe with the given file (which is moved, so pass a copy) and starts it with `--selftest`.
  Run it on a copy of the exe in a scratch folder.

## User data

Settings, pilots, station choices, caches, the ESI rate-limit timer, `alerts_state.json` and
`error.log` are kept in `%LOCALAPPDATA%\CapitalJumpPlanner`, or in `Documents\CapitalJumpPlanner`
if that can't be written.

- Versions up to 1.1.0 kept them in a `userdata` folder next to the exe. On first start the app
  copies that folder to the new place once, and leaves the old folder as it was.
- Unexpected errors go to `error.log`, one entry per distinct error per session.

## Updates

The built exe asks GitHub at every start whether there is a newer release (unless the user
turned *Check for updates at start-up* off), and doesn't offer a version the user chose to skip
again. This is one unauthenticated request to `api.github.com` for the repository in `UPDATE_REPO`
(`capjump/__init__.py`); while that is empty, the app never checks. When run from source, it
never checks by itself.

- A release is offered when it is published (not a draft or pre-release), its tag is a version
  such as `v1.2.0`, and it has `CapitalJumpPlanner.exe` and a checksum (GitHub's asset digest or
  a `CapitalJumpPlanner.exe.sha256` file).
- *Update and restart* downloads the new exe next to the running one, verifies its SHA-256,
  swaps the files and restarts. The old exe stays as `CapitalJumpPlanner.old.exe` until the new
  one has started. If the exe's folder is read-only (for example under Program Files), the app
  can't update itself.
- Windows Defender may keep the new exe open while it uploads it for analysis (event 2050 in
  its Operational log), for longer than anyone waits: it can be read then, but not renamed.
  So a download that can't be moved into place is copied there, and the file is removed at a
  later start. A download that is already whole and verified is used again, not fetched again.
- Any other file of the swap that is in use (Explorer, or the app reading a module out of its
  own exe) is waited for, `updater.IN_USE_WAIT_S` in all. If it stays in use the error names
  the file and, from Windows' Restart Manager, the program that has it (`updater.in_use_by`).
- `CHANGELOG.md` is packed into the exe. New sections are shown once after an update, and the
  whole file under ☰ → Help → What's new.

## Making a release

1. Raise `APP_VERSION` in `capjump/__init__.py` and add a `## <version> - <date>` section at the
   top of `CHANGELOG.md`. Its lines follow `docs/PATCH_NOTES.md`.
2. Run `build.bat`.
3. Run `.venv\Scripts\python.exe tools\make_release.py`. It runs the self-test and writes the
   exe, its `.sha256` file and `notes.md` to `release\v<version>\`. Nothing is uploaded.
4. On GitHub, create a release with the tag `v<version>`, paste `notes.md`, and attach the exe
   and the `.sha256` file.

## Data

| Data | Source |
| --- | --- |
| Systems, coordinates, gates, NPC stations, ship jump attributes and traits, type names | CCP Static Data Export via the [Fuzzwork CSV dump](https://www.fuzzwork.co.uk/dump/latest/csv/) |
| Undock rating per station model | [jambeeno.com/sta](https://jambeeno.com/sta) (CC BY 4.0, Jambe N'det), with an embedded snapshot as the fallback. Attribution in About, the README and `THIRD_PARTY_NOTICES.txt` |
| Incursions, kills and jumps in the last hour, sovereignty | CCP [ESI](https://esi.evetech.net/) public endpoints, at most once every 15 minutes |
| Killmails for the kill watch | The user's Wanderer server (`/api/map/systems-kills`), only while a kill watch is on |
| Contracts | Windows.Media.Ocr, then PaddleOCR's English text-line model ([RapidOCR](https://github.com/RapidAI/RapidOCR)'s ONNX conversion, Apache-2.0) run by [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT). Licences in `capjump/data/THIRD_PARTY_NOTICES.txt` |
| A Wanderer chain from a screenshot | The picture itself, read in the app (`capjump/wanderer_shot.py`) with the same text-line model. No request is made |
| The pictures behind system boxes in that chain | [Wanderer](https://github.com/wanderer-industries/wanderer) (MIT): the four empires' from its source, Pochven's from its asset site, which states no licence. Packed by `tools/pack_wanderer_art.py` into `capjump/data/wanderer_art`. Credited in About and `THIRD_PARTY_NOTICES.txt` |
| The statics and effects in that chain's boxes | Wanderer's data (`priv/repo/data/wormholeSystems.json` and `wormholes.json`, MIT): each J-system's static hole types and effect, and where each of those types leads. Packed by `tools/pack_wanderer_statics.py` into `capjump/data/wanderer_statics.json`. Credited with the pictures |

Dotlan has no public API, so the app links to Dotlan rather than scraping it.

CCP's Developer License Agreement (section 7.1) requires its copyright notice in the app:
`dialogs.CCP_NOTICE`, shown in About, and repeated in the README.

To rebuild the bundled data: `.venv\Scripts\python.exe -m capjump.sde_builder` (the same as
☰ → File → Update static data).

## Wanderer screenshots

A pilot without the map's API key can paste a screenshot of the Wanderer map (the link in
the Wanderer panel, `ui/shot_dialog.py`). `wanderer_shot.read()` turns the picture into the
chain the API would have given (`to_map()` returns a `wanderer.WandererMap`). Before it is
used, the dialog shows it drawn the way Wanderer draws its map (`ui/chain_view.py`), boxes
where they are in the screenshot, with the screenshot itself one click away in the same
place: it is checked by looking from one to the other, and corrected by clicking on a system
or a line.

With the API set up, the panel's API/Screenshot toggle (`WandererPanel.source`, set by
`_w_update_status` from `_w_shot_at`) reads one too. Its chain then stands in for the API's:
`_w_schedule`, `_w_fetch` and `_w_done` leave it alone while `_w_shot_at` is set, and *API*
(`_w_use_api`) clears it and reads the API again. A cancelled screenshot puts the toggle back.
Changing the connection in Settings clears it as well.

How it reads, after Wanderer's own source (SolarSystemNode, SolarSystemEdge,
`utils.getEdgeParams`, the theme files):

- **Boxes** are found by their shape and common size, whatever their fill. The map's
  background is the common colour the most boxes stand on. A box as dark as the map (the
  picture behind a Pochven system is all but black) is found by its border alone
  (`_frames`), once the other boxes have given the size.
- **Names** are the first text line of a box, matched to a system that exists; the class or
  security before the name is a check. Where the map shows a temporary name there, the
  system's own name is the second line, with what the map adds after it ("Tama 4J"). A
  picture behind the box can be taken for letters of the first line, so that line is read
  from up to four cuts (`_line(which=...)`: its first words, all of it, its place as it
  lies, that place up to the last bright pixel) and the reading the text model is surest
  of is kept. A second line that spells a system's name to the letter names the system
  even where no reading gave its security, but marked for a look. A security before the
  name rules out a wormhole system. A system whose name is nowhere on the picture keeps
  its place in the chain under a stand-in ID (`wanderer.stand_in`): it can't be an exit.
  Each line is cut from its share of the box's height (`HEAD`, `SECOND`), but at some
  zooms the browser puts the second line a few pixels higher. For a system that is still
  not named, the second line is read again with its text followed over the top of its
  strip (`_line(grow=True)`). Only then: the text model reads a line that fits its strip
  best from the cut it was made with, and a taller one can misread it ("Kadllina").
- **Shattered systems** aren't read from Wanderer's purple mark over the box: they, and
  only they, have a J0 name (`wanderer.shattered`). The chain view draws the mark.
- **Pochven, Thera and the Drifter systems** have a letter (P, T, D) where another system
  has its class or security, and a Pochven system its constellation (`wanderer.KRAIS`)
  where another has its region. Pochven is a class of its own (`wanderer.POCHVEN_CLASS`):
  no hole there takes a capital, so `hole_limit` doesn't count it as null-sec.
- **Status** is the tint of the box. Behind a k-space system there can be a picture: what
  is uneven there is no tint, nor is a smoother part whose colour fits no tint well
  (`SMOOTH_ROUGH`, `SMOOTH_FIT`, set from the made-up pictures). Wanderer lays the picture
  over the tint, and Pochven's is all but black: a Pochven system with a status may come
  back without one. (`tools/fake_wanderer.py` draws the tint over the picture, so its
  pictures don't show this.)
- **Pictures:** Wanderer can show a picture behind the systems of the empires and of Pochven
  (a pilot's setting). `Shot.art` says whether the screenshot has them, and the chain view
  then draws them too (`wanderer_art`: which region gets which, and how it lies in a box).
- **Drawn, not read:** a wormhole system's statics and effect (`wanderer_art.statics`,
  `effect`) come from its name, as they do in Wanderer. The chain view draws them where
  Wanderer does, and in the screenshot's own palette, map colour and box fill
  (`Shot.theme`, `background`, `fill`).
- **Holes:** for every pair of boxes, the curve Wanderer would draw between them is worked out
  and looked for, so crossing lines can't be confused. The outer line's colour is the time
  left, the core's the mass, the badge at the middle the size. No badge is "large",
  Wanderer's default: `wanderer.hole_limit` then goes by the two systems' classes.
- Not on a picture, so not read: a hole's type, a 4.5-hour lifetime, a frigate hole's mass,
  and where a line runs on behind another box.

Reading takes from under a second to over ten (most of it finding the boxes, by the
picture's size), so the dialog reads on its own thread (`shot_dialog.Reading`) under a
pop-up that locks it (`ReadingPopup`):

- `read()` takes a `step(share)` that it calls after every stretch of work with the share
  done, 0..1 and never going back. The share is the work done over the work expected, each
  part weighed by what it costs (the `COST_*` values, measured in seconds): within a few
  percent of the time gone on a long reading.
- The pop-up shows that share as a ring, and the time left at the pace of the steps so far.
  It can't be seen for its first 0.3 s, so a quick reading shows none.
- Between the two is a line to read while waiting (`shot_dialog.WAITING`), another every
  3.5 s, each once before any comes again. A new line has to fit the pop-up's width test.
- *Cancel* (or Esc, or closing the dialog) makes `step` raise `Cancelled`: the reading stops
  at its next step, at most about a second later, and the dialog shows what it showed before.

Testing it needs no real map:

- `tools/fake_wanderer.py <out dir> [count]` draws placeholder maps from chains in the form
  the map API gives them, in every Wanderer theme and setting, each with a JSON of that API
  output. `--api <file>` draws a saved API output. It needs `tools/fonts` and
  `tools/wanderer_assets` (CCP's Shentox, Arial, Oxygen; Wanderer's static data and box
  pictures): not in git, see the notes at the top of the file. Of these only the box
  pictures are in the app, as its own smaller copies.
- `tools/score_wanderer_reader.py <dir> [-v]` reads every picture and compares the chain with
  its API output, fact by fact.
- `tests/test_wanderer_shot.py` does the same on seven small pictures in `tests/wanderer_maps`.

## Mechanics

- 1 LY = 9.46e15 m (the EVE/Dotlan constant). Distance is straight-line 3D.
- Range = base × (1 + 0.2 × JDC). Fuel = fuel/LY × LY × (1 − 0.1 × JFC) × ship-trait bonuses,
  rounded down per jump as Dotlan does. Checked against Dotlan: Rhea 5/4/4, Jita → Yvangier =
  34,133 isotopes.
- No jumps into high-sec (true sec ≥ 0.45), Pochven, Zarzakh or Jove regions.
- An incursion jams every cyno but a covert one in its systems, at any influence (EVE
  University's wiki; CCP's own pages don't say). So for every ship but a Black Ops
  (`routing.cyno_jammed`) they are no midpoint, no exit picked for a trip home or a
  contract, and not in a jump range. One the user names (a waypoint, the destination, the
  exit beside Home) is still planned, with a *No cyno* warning.
- Kills and jumps in the last hour add to a midpoint's station penalty, never at the cost of a
  jump, and only while the live data is under 2 hours old. Kills are a line through
  `routing.KILL_POINTS` (3 kills a quarter point, 10 a half, 21 one, 50 two, level after):
  every kill counts (`kill_penalty`), so of two midpoints alike the one with fewer is taken.
  Jumps count in steps (`JUMP_STEPS`).
- A jump freighter's or a Black Ops' route to high-sec (`highsec.py`, for the ships in
  `wanderer.GATE_GROUPS`) ends at an entrance: a system it can jump to with a stargate into the
  destination's high-sec, reached from there without leaving high-sec (`gate_tree`, the game's own
  safer route). Every entrance is scored in gates: its gates to the destination, `JUMP_GATES` (5)
  per jump to it, and `RISK_GATES` (20) per penalty point of its dock, of its kills and jumps, of
  the kills at the midpoints on the way to it (`Planner.reach_all`, so an entrance with fewer kills
  isn't taken for a way there through more), and of the kills on its gates (`gate_risk`: every kill
  in a system between the entrance and the destination, by `pass_penalty`: close to a gate a kill up
  to a hotspot's 20, where a kill landed in is close to 2 gates). So one more jump is taken only when it saves at least 5 gates (level on the
  score, the fewer gates win), and a questionable dock or 10 kills is worth 10 gates or two jumps
  more to avoid. The jumps are those of the route as planned, with *Least fuel* too: each is a cyno.
  `Planner.reach` gives the jumps to every entrance from one search. The stop before the destination
  counts as an entrance without a jump or a penalty of its own when it has such a gate: an origin
  competes with the others on its gates, and a waypoint is kept for up to `NAMED_GATES` (10) gates
  more than another would take. A high-sec origin in the same high-sec is flown by gate when no jump
  saves enough. From Home, the exit and the entrance are chosen together.
- The same ships may start a route out of high-sec with one stargate (`highsec.gate_start`, the
  *Gate before first jump* switch, `gate_first` in the settings, off by default): the first jump is
  made from a system beside the origin, in high-sec and not a kill hotspot (`highsec.starts`), when
  the route from there has a jump fewer and costs less by `highsec.cost`, the entrance's score for a
  whole route, with the gate as one and `RISK_GATES` per `pass_penalty` point of the kills where
  it leads (of two systems to gate to, the one with fewer). With *Least fuel* it also has to use no
  more fuel. The systems
  beside the origin share one search: from the first waypoint or destination back to them all
  (`Planner.plans_to`), or with a destination in high-sec outward from them all to every entrance
  (`Planner.reach_any`); the winner is then planned as any route. The window plans it for every
  route, and shows it as a note with a link when the switch is off (`MainWindow.gate_start`,
  `GateStart.used`). A route that uses Home has none.
- Fatigue uses the ship's fatigue multiplier from the SDE: cooldown = max(fatigue/10, 1 + effLY),
  capped at 30 min; fatigue = max(fatigue, 10) × (1 + effLY), capped at 5 h.
- Fuel bay: SDE attribute 1549, or `model.FUEL_BAY_M3` by ship group when the data file has
  none (every ship in a group has the same bay). `Route.refuel_stops()` gives the stops to
  leave with a full bay.
