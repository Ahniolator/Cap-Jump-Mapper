# Capital Jump Planner

A Windows desktop jump-route planner for EVE Online capitals, modelled on the
[Dotlan jump planner](https://evemaps.dotlan.net/jump), with station "kickout" safety from
[jambeeno.com/sta](https://jambeeno.com/sta).

## Running

- **Built app:** `dist\CapitalJumpPlanner.exe`. It is a single self-contained file (about 36 MB),
  with Python, Qt, numpy and the universe data packed inside. Copy it anywhere.
  - **User data** (pilot profiles, settings, station choices, caches and the ESI rate-limit timer)
    is kept in `%LOCALAPPDATA%\CapitalJumpPlanner`, or in `Documents\CapitalJumpPlanner` if that
    can't be written. Run from source, the project's own `userdata` folder is used instead.
  - Versions up to 1.1.0 kept it in a `userdata` folder next to the exe. On first start the app
    copies that folder's contents to the new place, once, and leaves the old folder as it was.
  - If the exe's own folder is read-only (for example under Program Files), the app can't update
    itself there.
  - Unexpected errors are written to `error.log` in the user data folder (one entry per distinct
    error per session), and the app says so once.
  - At start-up the exe unpacks itself (about 85 MB) to `%TEMP%\_MEIxxxxxx`, and deletes it on exit,
    so the drive holding `%TEMP%` needs that much free space. Start-up takes about 3 seconds.
  - `CapitalJumpPlanner.exe --selftest` checks the packaged data, routing, SSL, Qt and the bundled
    changelog and writes `selftest.log` in the user data folder (no network access). It doesn't
    copy data from an older version's folder.
  - `CapitalJumpPlanner.exe --selftest-update <new exe>` checks the updater's file swap: it replaces
    the exe with the given file (which is moved, so pass a copy), starts it with `--selftest`
    and that run removes the old copy. Run it on a copy of the exe in a scratch folder.
- **From source:** `.venv\Scripts\python.exe run.py`
- **Rebuild the exe:** `build.bat` (uses `CapitalJumpPlanner.spec`, which leaves out Qt parts the app never uses)

## Features

- Ship picker grouped by hull class, with type-to-search (every jump-capable hull in the SDE).
- **Settings (menu bar → Settings, Ctrl+,):** everything that is set once and rarely changed lives
  in one dialog, so the main window only shows what you change while planning. Each page also has
  its own entry in the Settings menu.
  - **Pilots:** named pilot profiles with EVE-style skill bars (Jump Drive Calibration, Jump Fuel
    Conservation, Jump Freighters). New, Rename and Delete are here too. The planner's **Pilot** box
    picks who you are flying, shows their skills on one line, and has an *Edit...* button that opens
    this page.
  - **Routing:** the kickout-station rule and avoiding live incursion systems. The planner shows
    both in one line under *Midpoints*, with a *change* link.
  - **Map & display:** stargate lines, map text size and interface size.
  - **Wanderer:** server, map and API token.
  - **Alerts & tray:** desktop alerts on/off, keep running in the system tray, and the watched
    systems for exit alerts (with *Send test notification*).
  - Nothing changes until you press **Save**. A watched system that can't be used (unknown,
    high-sec, or a hull that can't use wormholes) stops the save and opens that page.
- Origin, destination and ordered waypoints, with autocomplete over all systems. Fields turn red for
  unknown systems and amber for high-sec/no-cyno destinations.
- **Optimize:** fewest jumps, or least fuel.
- **Midpoints:** any system, prefer NPC-station systems, or stations only.
- **Kickout** (Settings → Routing): allow, avoid kickout, or avoid kickout + questionable undocks.
  When station midpoints are on, safer undocks are always preferred if they cost no extra jumps.
- Avoid live incursion systems (ESI), also in Settings → Routing.
- **Live data** (ESI: incursions, kills, jumps, sovereignty) refreshes by itself once it is 30
  minutes old, and never more than once every 15 minutes. The line under the route table turns
  amber once the data is over an hour old. If ESI fails (daily downtime, no connection), the parts
  that failed keep the data the app already had; the tooltip says which.
- Route table, left to right: system, security, region; undock rating, runway and the best station
  to dock at; kills and jumps in the last hour; then LY, fuel, stargate jumps between hops, jump
  cooldown and jump fatigue; and sovereignty.
- **System panel and docking stations:** click a system on the map to open a side panel. It lists
  every NPC station in the system with undock rating, runway, direction and station type, plus sov,
  kills and jumps. Choose where to dock with a double-click or *Dock at selected station*, or with the
  drop-down in the route table's station column. Choices are remembered per system and used in the
  table, the warnings and *Copy route*. *Reset to safest* returns to the automatic pick.
- **Alternative midpoints** (double-click a row): choose any system in range of both neighbours, as on Dotlan.
- **Map:** top-down true-position or schematic layout; route overlay; jump-range ring with every
  jumpable system in range highlighted. Hover for details, click to range from a system, right-click to
  set origin/destination/waypoint, scroll to zoom, drag to pan.
  - **Region names** (zoomed out) step aside for route, exit and trade-hub labels and for each
    other. They have a dark outline so they stay readable over system dots. A name with no free
    spot near its region's centre is left out.
  - The note at the bottom of the map sits on a plate and is shortened so it never runs into the
    live-data key.
- **The route updates automatically** about 0.15 s after any change. The line under the options
  shows whether it is up to date, still updating, or has no route. **Route → Plan route**
  (Ctrl+Enter) re-plans by hand.
- **Trade hubs:** Jita, Amarr, Dodixie, Rens and Hek always show a yellow triangle outline and a
  yellow name at every zoom level; other labels make room for them.
- **Live map layers (ESI):**
  - **Sansha incursions** appear as olive-gold, nebula-like clouds with a thin solid outline,
    drawn around the infested systems.
    Each system's cloud is limited by its distance to the nearest system that isn't in the
    incursion, so the cloud never reaches one. Nearby gate-connected infested systems melt into
    one rounded cloud; far-apart ones get their own glow, and a link breaks where another system
    sits on the gate line. Two noise textures, one coarse and one fine, keep the clouds detailed
    and smooth at every zoom level. On the whole-map view the clouds get a minimum size so they
    stay visible; that fades out as you zoom in.
  - **Hotspots:** systems with more than 20 ship + pod kills in the last hour get a soft disc
    with a faint ring. It is small and amber-orange just above 20 kills and grows to
    full size and red at 100 or more.
  - Both are tagged next to the name when a system is hovered or selected, and described in the
    tooltip and System panel (incursion state, staging system, influence, mothership; kill
    counts). A key in the map's bottom-right corner shows while either layer is present.
- **Wanderer integration (Wanderer tab):** connects to your Wanderer map and shows jump range from
  the k-space exits your chain opens into.
  - **Start point:** every system with the status **Home**.
  - **Path:** every hole between home and an exit must fit the selected ship. The check uses the
    hole type's max jump mass from CCP's data when Wanderer records the type, otherwise the size a
    mapper set. Failing both, it goes by the system classes. A hole taken as capital or
    freighter size only because of the classes it joins is flagged "size not confirmed".
  - **Warnings:** mass-reduced, mass-critical, end-of-life holes and exits marked
    Warning/Target/Dangerous are flagged, not excluded.
  - **Security:** exits must be in low- or null-sec. High-sec exits and stargates count only for
    jump freighters and Black Ops battleships, which can jump out of high-sec. Supercarriers and
    titans can't use wormholes.
  - **Map overlay:** rings from every exit and all reachable systems in teal, plus an exit list
    showing jumps to your destination.
  - **Subcapital exits:** tick *Show subcapital exits from Wanderer* to also list every other
    k-space system that a chain of connections links to home, whatever the hole sizes. These
    exits get the same teal marker and name on the map, but no range ring and no highlighted
    systems, because the selected ship can't jump from them.
    - With a Black Ops battleship selected, exits behind large holes are ones it can use, so they
      get the jump range, high-sec exits included. Exits behind medium or small holes never do.
    - Stargates and jump bridges on the map count as links for these exits.
  - **Labels:** an exit that has its own name or tag on the Wanderer map shows it in brackets
    after the system name, for example "9-ZA4Z (241)". The Via column uses the map's names too.
  - **Size column:** the largest hole size (Small, Medium, Large, Freighter, Capital) that still
    links home to the exit, taking the widest way through the chain. A hole's size comes from
    its type, else from the size a mapper set, else from the system classes: capital between
    C5/C6 and C5/C6 or low/null-sec, freighter between C5/C6 and high-sec, medium for any hole on
    a C1, small for small shattered systems, and large otherwise.
  - **Refresh:** every 60 s while enabled.
  - **Setup:** Settings → Wanderer takes your server, map and API token. To get the token in Wanderer,
    open your map's *Settings*, go to *Public Api*, press *Generate* and copy the key. The token is
    stored encrypted for your Windows user.
- **Exit alerts (Settings → Alerts & tray):** a Windows notification when your chain opens a new
  exit within a set number of **cyno jumps** of a watched system.
  - **Watches:** each watched system has its own hull, Jump Drive Calibration level and maximum
    number of jumps. Every hole between home and the exit must fit that hull (same rules as the exit
    list). The jump count uses that hull's range with any low/null system as a midpoint, which is
    what the route planner gives with *Midpoints: Any*. Watched systems must be in low- or null-sec.
  - **What counts as new:** after each Wanderer refresh (every 60 s) the app compares the
    exit/watch pairs in range with the previous refresh. All new pairs from one refresh go into
    **one** notification (up to four lines, then "+N more").
    - Exits already in range when you add a watch, or when you switch to another map, are recorded
      without alerting.
    - A pair that disappears and comes back alerts again only after an hour.
    - What has been seen is kept in `alerts_state.json` in the user data folder, so restarting
      doesn't repeat alerts. Exits that opened while the app was closed are announced on the first refresh.
  - **Notifications:** clicking one opens the window on the Wanderer tab with the first new exit
    selected on the map. The Wanderer tab shows the alert status, the exits in range now and the
    last alert.
  - **System tray:** with *Keep running in the system tray* on (the default), closing the window
    hides it to the tray and alerts keep coming. The tray icon's right-click menu has:
    - Show/Hide the window;
    - the current status;
    - a *Desktop alerts* on/off switch;
    - *Snooze alerts* for 1, 4 or 8 hours, and *Resume alerts*;
    - *Show last alert again*;
    - *Alert & tray settings...* (opens Settings);
    - *Quit*.

    Clicking the tray icon shows the window. **File → Exit** also quits fully.
  - **One copy:** starting the app again while it is already running in the tray brings up the
    existing window instead of starting a second copy.
  - Alerts need *Show capital exits from Wanderer* switched on, since that is what refreshes the map.
- **Cap move kill watch:** right-click an exit in the Wanderer tab and tick
  *Cap move: watch this route for kills*. The exit gets a ⚑ flag. While it is flagged, the app
  alerts on new killmails in:
  - every system on the hole route from home to that exit, including home and the exit itself;
  - every system one connection off that route on the Wanderer map.

  The route uses the ship that was selected when you set the flag. It is re-checked on every
  Wanderer refresh, so new or collapsed holes change the watched systems.
  - **Where kills come from:** only your Wanderer server. Its `/api/map/systems-kills` endpoint
    uses the same map API token and returns the last hour's killmails for the systems on your
    map. The app reads it with the normal 60-second map refresh, and only while a cap move is
    flagged. Nothing is requested from zKillboard.
  - **What counts as new:** kills already on the route when you set the flag (or when the app
    starts) are listed but don't alert. After that, every killmail Wanderer reports for the
    first time alerts, as long as it is in a watched system and under an hour old. A system that
    joins the route later doesn't replay its older kills.
  - **Notifications:** all new kills from one refresh go into one notification. Each line gives
    the ship, system, on route or one hole off, ISK value, attackers, NPC if it was an NPC kill,
    and how long ago it happened.
    - If a hole collapses and the exit can no longer be reached, you get one
      *Cap move route lost* notice. The flag stays until you clear it.
  - **Wanderer tab:** shows the route, how many systems are watched, when kills were last read
    (or the error, for example if the server has no kills API), and the latest kills on or next
    to the route. Each ship name opens that killmail on zKillboard in your browser.
    - **clear** removes the flag, including when the exit is no longer in the list.
    - You can also untick the flag in the exit's right-click menu.
  - Uses the same *Desktop alerts* switch and snooze as exit alerts.
- **Scales with the window:** fonts, spacing, controls and map text are all sized relative to
  the window (reference 1600×980), so the layout looks the same on 1080p, 1440p or 4K screens.
  **Settings → Map & display** adjusts the interface size (85–130%) and fine-tunes map text. The
  map toolbar wraps onto extra rows in narrow windows.
  - **Short, narrow or unusually shaped windows:** if the planner column would not fit, the scale
    is lowered until it does (to about 72%), so controls are never cut off. A 1366×728 laptop
    window shows everything without scrollbars.
  - **Compact layout:** below 1200 px wide, the System and Wanderer panels move into tabs next to
    the route table under the map. The planner column scrolls vertically if needed, and the map
    keeps about two thirds of the height. Clicking a system brings up its tab. At larger sizes the
    normal three-column layout returns.
- **Fast map:** stargates, systems, regions and the route are cached as an image, so hovering and
  panning only redraw the light overlay. While you drag, the next cached image and label layout
  are prepared ahead in small slices between mouse moves, so dragging stays smooth at every zoom
  level. Off-screen stargate lines are skipped. While the wheel turns, frames are drawn with
  cheaper anti-aliasing, then there is one full-quality redraw.
- Copy the route to the clipboard, or open the same route on Dotlan to cross-check.

## Updates and releases

- **In the app:** the built exe asks GitHub once a day whether a newer release exists (Help → Check
  for updates does it on demand). The dialog shows the notes of every version you skipped.
  *Update and restart* downloads the new exe next to the running one, verifies its SHA-256,
  swaps the two files and restarts. The previous exe stays as `CapitalJumpPlanner.old.exe` until
  the new copy has started. The user data folder is not touched.
  - The check is one unauthenticated request to `api.github.com` for the repository named in
    `UPDATE_REPO` (`capjump/__init__.py`). While that is empty, the app never checks.
  - A release is offered when it is published (no draft, no pre-release), its tag is a version
    such as `v1.2.0`, and it carries `CapitalJumpPlanner.exe` and a checksum (GitHub's own asset
    digest, or a `CapitalJumpPlanner.exe.sha256` file).
  - Run from source, the app never checks by itself, and the dialog links to the release page.
- **What's new:** [CHANGELOG.md](CHANGELOG.md) is packed into the exe. The app shows the new
  sections once after an update, and the whole file under Help → What's new.
- **Making a release:**
  1. Raise `APP_VERSION` in `capjump/__init__.py` and add a `## <version> - <date>` section at the
     top of `CHANGELOG.md`.
  2. Run `build.bat`.
  3. Run `.venv\Scripts\python.exe tools\make_release.py`. It checks the exe and writes the exe,
     its `.sha256` file and `notes.md` to `release\v<version>\`. Nothing is uploaded.
  4. On GitHub, create a release with the tag `v<version>`, paste `notes.md` and attach the exe
     and the `.sha256` file.

## UI conventions

Capitalization, wording, table and spacing rules for everything the app shows are in
[docs/UI_CONVENTIONS.md](docs/UI_CONVENTIONS.md). New and changed UI follows them.

## Data sources

| Data | Source |
| --- | --- |
| Systems, coordinates, gates, NPC stations, ship jump attributes and traits | CCP Static Data Export via [Fuzzwork CSV dump](https://www.fuzzwork.co.uk/dump/latest/csv/) |
| Undock safety per station model | [jambeeno.com/sta](https://jambeeno.com/sta) (an embedded snapshot is the fallback) |
| Incursions, kills/jumps (last hour), sovereignty | CCP [ESI](https://esi.evetech.net/), public endpoints |
| Killmails for the cap move kill watch | Your Wanderer server (`/api/map/systems-kills`, map API token; only while a cap move is flagged) |
| Ship and structure names when Wanderer gives only a type ID | CCP SDE (`invTypes`/`invGroups`) via Fuzzwork |

Dotlan has no public API, so the app links to Dotlan rather than scraping it. **File → Update static
data** re-downloads the SDE and the kickout table. Do this after an expansion.

To rebuild the bundled data from the command line: `.venv\Scripts\python.exe -m capjump.sde_builder`

## Mechanics

- 1 LY = 9.46e15 m (the EVE/Dotlan constant). Distance is straight-line 3D.
- Range = base × (1 + 0.2 × JDC). Fuel = fuel/LY × LY × (1 − 0.1 × JFC) × ship-trait bonuses,
  rounded down per jump as Dotlan does. Jump Drive Economizer modules are not included.
  This is checked against Dotlan: Rhea 5/4/4, Jita → Yvangier = 34,133 isotopes.
- You can jump out of high-sec but not into it (true sec ≥ 0.45), nor into Pochven, Zarzakh or Jove regions.
- Fatigue is an estimate. It uses the ship's fatigue multiplier from the SDE, cooldown = max(fatigue/10,
  1 + effLY) capped at 30 min, and fatigue = max(fatigue, 10) × (1 + effLY) capped at 5 h. It assumes
  each jump is taken as soon as the cooldown ends.

## Tests

`.venv\Scripts\python.exe -m unittest discover tests`
