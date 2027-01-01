# Changelog

One section per released version, newest first. The heading is `## <version> - <date>`; the
version matches `APP_VERSION` in `capjump/__init__.py`. The app shows these notes under
☰ → Help → What's new, and `tools/make_release.py` copies a section into the GitHub release.
From 1.5.2 on, a section follows `docs/PATCH_NOTES.md`: one short line per change, under *New*,
*Changes* and *Fixes*.

## 1.5.7 - 1 January 2027

> **Pre-release:** Not on the Releases page yet.

### Changes

- A failed update now names the file that is in use and the program that has it open.

### Fixes

- Fixed an update failing while Windows Defender still had the downloaded file open.

## 1.5.6 - 31 December 2026

### Changes

- Every kill in the last hour now counts against a midpoint or a high-sec entrance (was none under 3 kills).
- Kills on the gates to a high-sec destination now all count against its entrance (was only over 20 kills).
- Kills at the midpoints on the way to a high-sec entrance now count against that entrance.
- *Gate before first jump* now counts the kills in the system it gates to, taking the one with fewer.

## 1.5.5 - 31 December 2026

### New

- Added *Gate before first jump* under *More options*, starting a route with one stargate when that saves a jump.
- Added the gate only for jump freighters and Black Ops ships, with the origin and gate system both in high-sec.
- Added a note under a route's totals when a gate first would save a jump, with a link to switch.

### Changes

- One more jump to a high-sec entrance is now taken only when it saves 5 gates (was half a gate).
- *Least fuel* now counts a route's jumps, not its light years, when picking a high-sec entrance.

## 1.5.4 - 13 December 2026

### Changes

- Routes to a high-sec destination now work for Black Ops ships as they do for jump freighters.
- Entrances to high-sec are now picked for safety first, then the fewest gates, then the fewest jumps.
- A kill hotspot on the gates to a high-sec destination now counts against its entrance.

## 1.5.3 - 10 December 2026

### New

- Added routes to a high-sec destination for jump freighters, ending at the safest entrance with the gates from there.
- Added a *No cyno* warning when a route lands in an incursion system, where only covert cynos can be lit.
- Added a *Kill hotspot* warning when a route lands in a system with over 20 kills in the last hour.
- Added the stargates from the entrance to a high-sec destination as a dashed line on the map.
- Added the *No cyno* warning to the contract scanner when its destination is in an incursion system.

### Changes

- Midpoints now avoid systems with more kills and jumps in the last hour, without adding a jump.
- Midpoints, jump ranges and chosen exits no longer include incursion systems, except for Black Ops ships.
- *Avoid incursions* now shows only with a Black Ops ship selected.
- *Alternative midpoints* now marks incursion systems.

### Fixes

- Fixed systems under a temporary name not being named in a Wanderer screenshot with pictures behind them.
- Fixed a long name on a system's second line not being read in a small Wanderer screenshot.

## 1.5.2 - 6 December 2026

### New

- Added a *Reset route* button, the red ⛔ before the route box.
- Added *Watch for exits* to the map's right-click menu: an exit alert for the ship and
  skills in use.
- Added *From Home via exit* and *To Home via exit* to the map's right-click menu on an exit.
- Added an *API* | *Screenshot* toggle to the Wanderer panel, to use a screenshot's chain in
  place of the API's.
- A double-click on a contract now plans its trip.

### Changes

- The route is no longer remembered: the app starts with an empty route, and your saved
  route is cleared.
- Enter on the origin now moves on to an empty destination.
- Tab now takes the first match for part of a system's name, and Enter does for a ship's.
- A click on a field that holds a name now selects the name.
- *Remove from route* is now first in a route card's right-click menu.
- Moved the route options next to the route box (were at the far end of the bar).
- Moved the kickout station and incursion rules from Settings to *More options*.
- With no route, the route table's headers, the buttons over it and *Fit route* are now
  hidden.
- *Start move* is now hidden when it can't be used (was greyed).
- Kill watch now pauses while a screenshot's chain is in use.
- The contract scanner now counts cynos: *Cynos to* the destination, *Cynos home* and
  *Cynos to exit* (were *Jumps* and *Exit*).
- With *Home* on, the contract scanner's exit column now only names the exit.
- A pilot's name is now typed on the Pilots page; removed *Rename...* and its name box.
- Tooltips now show after 0.4 s (was 0.7 s).

## 1.5.1 - 4 December 2026

### Improvements

- **Typing a system:** the route box, the search box over the map, the other system fields
  and the name on the *As read* screen show ✓ and ✕ while you type. ✓ takes the system (the
  first match for part of a name), and so does Enter in the route box. ✕ puts back what was
  there, and so does Esc.
- **Reading a screenshot:** names come out right at more zoom levels. At some, the second
  line sat higher in its box than the app looked for it, and a digit of the J-code was
  misread.
- **As read screen closer to Wanderer:** each wormhole system shows its statics and the
  square of its effect, and the map and boxes are drawn in your screenshot's own colours.
  Point at a system for its statics' hole types and its effect by name.
- **Shattered systems:** on the *As read* screen a shattered system has Wanderer's purple
  mark over its box. The Wanderer exits and the holes on a route call it a shattered C5 (or
  whichever class it is).

## 1.5.0 - 3 December 2026

### New

- **Wanderer without an API key:** copy a screenshot of your Wanderer map and press
  *Read a screenshot* in the Wanderer panel. The app reads the systems, the holes and each
  hole's size, mass and time left, in every Wanderer theme, Pochven systems included. Your
  exits, *Home* in the route box and wormholes between k-space systems then work as they do
  with a key.
- **Check what was read:** the chain is shown drawn the way Wanderer draws it, box
  backgrounds included, with your screenshot in the same place behind a switch. What needs
  a look is outlined in amber. Click a system to type its name, click a line to change its
  size, mass or time left, and right-click a system to set Home, its status or a line that
  was missed.
- **While it reads:** a large screenshot takes a few seconds. A pop-up shows how far the
  reading is and the time left. *Cancel* stops it and keeps the chain you had.
- **How old it is:** the Wanderer panel says when the screenshot was read, in amber after an
  hour. *Read another* replaces the chain. Kill watch needs the map's API key.

### Improvements

- **Pochven:** a hole into or out of Pochven with no size set is a large hole. It was taken
  for a capital hole when the other end was a C5 or C6.

## 1.4.2 - 1 December 2026

### New

- **Home through a chosen exit:** right-click an exit for *Plan route* → *From Home via exit*
  or *To Home via exit*. The route box gets *Home* with that exit beside it, and your
  destination (or origin, going home) and waypoints stay. An exit next to *Home* in the route
  box is always the one used, even where another has fewer jumps.

## 1.4.1 - 1 December 2026

### New

- **Move mode:** the ▷ button over the route table steps through the route one jump at a time.
  The next system is selected and its name is copied to your clipboard. Press *Jumped* after
  each jump: its cooldown counts down, and you get a notification when it ends if the app
  isn't in front.
- **Find system:** a search box at the top of the map selects a system by name.
- **Fuel bay check:** when a route needs more fuel than your ship's fuel bay holds, the summary
  says where to refuel; point at it for how much more to carry in the cargo hold. The summary
  also names the isotope your ship burns.
- **Wormholes between k-space systems:** a wormhole on your Wanderer map that joins two k-space
  systems shows on the map as a teal arc, if your ship fits through it. Point at either system
  for the hole's type and warnings.
- **Travel time** is in the route summary. Total light years moved to its tooltip.
- **Plan route to an exit:** right-click an exit for *Plan route* → *From exit* or *To exit*.

### Improvements

- **Route warnings** share one line under the totals, a few words each. Point at the line for
  each one in full.
- **Kill watch** is a switch over a route that goes through your chain, in place of the exit's
  right-click option. It follows the route when your chain changes and the route goes through
  another exit.
- **Wanderer exits:** each exit shows how many holes it is from home. *Size not confirmed* is a
  quiet note and no longer an amber warning, and when Home picks an exit, a chain with only that
  note ranks ahead of one with a real warning. With Home as the destination, the column of
  jumps to the destination is left out.
- **Map:** the exits' jump range shows only while the Wanderer tab is open or the route uses
  Home. The lines at the top left say what each colour is.
- **Jump range:** the selected system's range always shows with a selection. The *Jump range
  from* option is gone.
- **Map labels** no longer cover each other. Where the route is crowded, a midpoint shows only
  its number, and an exit or trade hub only its marker.
- **Route table:** a narrow window drops the Region column before the table scrolls sideways.
- **System panel:** with nothing selected, it shows your destination. *Dock here* shows only
  when you select a different station.
- **Contract scanner:** 9 columns, down from 14. Region, light years, fuel units and issuer
  are in tooltips, and the exit shows with its jumps. Headers line up with their columns.
- **Alternative midpoints:** 7 columns, down from 12. The dot before a station is its undock
  rating, and *Fuel* shows what each midpoint adds or saves against the current one.
- **One name per thing:** *Station*, *Waypoint*, *Ship*, *API key* and *Undock rating*
  everywhere, and shorter labels and placeholders.

### Fixed

- **Alerts & tray:** the *JDC* drop-down of a watched system showed no value.
- Double-clicking the first or last row of the route table no longer opens a message.
- A station name too long for the route table ends in "…" and no longer runs up to its
  drop-down arrow.

## 1.4.0 - 30 November 2026

### New

- **Home in the route box:** type *Home* as the origin or destination to plan a trip home or
  out of home through your Wanderer chain. The app picks the exit with the fewest jumps; at the
  same jumps a chain without warnings wins, then the one with the fewest holes. The holes
  between the exit and home are rows in the route table, with each hole's type and warnings,
  and the route is planned again whenever the chain changes.
- **Contract scanner:** *Nearest exit* is now *Home*. Each contract is totalled to the exit that
  gets it home, ranked the same way, and *Plan route* plans the trip all the way home. Point at
  an exit for its holes and warnings.

## 1.3.2 - 30 November 2026

### Improvements

- **About** has a *Legal* section with CCP's copyright notice. CCP hf. is now Fenris Creations
  ehf.
- **Undock ratings** credit *Jambe's EVE Kickout Station Guide* by Jambe N'det (CC BY 4.0), in
  About and under *Third-party notices*.
- **Updates:** the app checks for a new version every time it starts, not once a day. *Skip
  this version* still stops it from offering that version again.

## 1.3.1 - 29 November 2026

### New look

- **One command bar** across the top: pilot, ship, route, options and the live data mark. The
  map, the route table and the side column are rounded panels, and the side column switches
  between *System* and *Wanderer*.
- **Route box:** each system is a card. Drag a card to reorder the route; *+ Waypoint* adds a
  system as the new destination, as in EVE (up to 6 waypoints); ↔ swaps origin and
  destination.
- **Pilot and ship:** click either box for its list. The pilot list ends with `<Create new>`;
  right-click the pilot box to edit skills.
- **Route table:** the dot before a station is its undock rating; point at it for the runway.
  Jumps in the last hour, sovereignty and stargate jumps moved to tooltips and the System
  panel.
- **One menu** under the ☰ button (File, Settings, Help) replaces the menu bar. Messages show
  briefly in the bottom-left corner instead of a status bar.

### Improvements

- **Contract scanner:** *Scan contracts* is now under the side column. *Nearest exit* totals
  each contract to the nearest Wanderer exit your ship fits through instead of a destination.
- **Tour:** each step outlines only what it describes, and a new install sees an example route
  during the tour.
- **Live data:** click the *Live* mark to refresh.
- The window title shows the app's version.
- *Open user data folder* and *Copy error report* moved to Help → About.

### Removed

- **Keyboard shortcuts** (F5, Ctrl+Enter, Ctrl+Shift+C/O/V, Ctrl+,) and the Route menu: every
  action is a button, and the route plans by itself. Paste a Dotlan link into a system field
  to open it.
- **Copy as EVE links:** EVE drops links from pasted text, so they never worked in game.
- Right-click entries that repeated a click (system details, jump range, fit route).

## 1.3.0 - 28 November 2026

### New

- **Contract scanner:** the button under the route table (or Route menu, Ctrl+Shift+V). Paste,
  open or drop a screenshot of EVE's contract search and each contract is listed with its system,
  price, jumps and fuel to your destination, fuel cost, total, and the nearest Wanderer exit.
  - The trips are for the ship typed in the search box, with your pilot's skills. If *Exact
    type match* isn't ticked in the screenshot, a warning says that some contracts may not
    contain that ship.
  - Plan route puts a contract's trip in the main window; Copy table copies the list.
  - The screenshot is read on your computer by Windows' own text recognition and an English
    text model (PaddleOCR) that reads the game's font reliably. A value it isn't sure of is
    shown in amber and can be corrected with a double-click.

## 1.2.0 - 19 November 2026

### New

- **First-start setup:** a new install asks for your pilot, their jump skills and your main ship,
  and what closing the window does, before the app opens.
- **Guided tour:** a walk through the main features on the real window, right after the setup
  and any time from Help → Take the tour.
- **Open user data folder:** in the Help menu, for your settings and the error log.
- **Themes:** three dark (Midnight, the original look and still the default; Graphite; Abyss)
  and four light (Daylight; Parchment; Blossom, pale pink; Sage, pale green), in Settings →
  Map & display. They apply at once, and the map stays dark in every theme.
- **Colour-blind friendly mode:** in Settings → Map & display. Undock ratings get symbols
  (✓ Safe, ! Questionable, ✕ Kickout) and colours that stay apart for red-green colour
  blindness.
- **Copy error report:** in the Help menu and on the error message, for pasting to the
  developer. It leaves out your Windows user name.
- **Open Dotlan link:** in the Route menu (Ctrl+Shift+O), or paste a Dotlan link into a system
  field. A Dotlan route or jump range opens in the app, with a preview first.
- **EVE links:** Route → Copy route as EVE links, and *Copy EVE link* on the map's and the route
  table's right-click menus. Pasted into EVE, systems and stations become links.

### Improvements

- **Settings on one page:** pilots, routing, map and display, Wanderer, and alerts and tray are
  sections of one scrolling page instead of tabs. The Settings menu still opens each section.

## 1.1.1 - 17 November 2026

### Fixes

- **Fuel:** fuel per jump is rounded down, as Dotlan does, so the Fuel column matches Dotlan.
- **Map:** no longer goes blank after the window is made very small.
- **Live data:** if ESI fails (daily downtime, no connection), the parts that failed keep the
  data the app already had instead of going empty. The tooltip says which.
- **Wanderer:** the To dest. column updates when the live incursion list changes.
- **Pilot names** with `<` or `&` show correctly in Settings.

### Improvements

- **Live data age:** the line under the route table shows how old the data is, in amber once it
  is over an hour old.
- **Automatic refresh:** live data refreshes by itself once it is 30 minutes old, and still never
  more than once every 15 minutes.
- **Settings folder:** pilots, settings and caches are now kept in
  `%LOCALAPPDATA%\CapitalJumpPlanner` (or `Documents\CapitalJumpPlanner` if that can't be
  written) instead of next to the exe. Your existing data is copied there the first time you
  start this version.
- **Error log:** unexpected errors are saved to `error.log` in that folder, and the app tells you
  once.
- **Read-only folder:** if the exe's folder can't be written to (for example under Program
  Files), the update dialog explains why the app can't update itself there.

## 1.1.0 - 16 November 2026

### Updates

- **Automatic updates:** the app checks GitHub once a day for a new version, shows what changed
  and installs it with one click.
- **What's new:** these notes are shown once after an update and any time from the Help menu.

### Wanderer

- **Exits:** reads your Wanderer map every 60 s and lists the k-space exits linked to Home that
  the selected ship fits through.
- **Jump range:** each usable exit gets a teal marker and a range ring, with the systems in range
  highlighted.
- **Subcapital exits:** an option lists every exit linked to Home, with a Size column for the
  largest hole size that reaches it.
- **Black Ops:** they fit large holes and can use high-sec exits.
- **Labels:** exits show their name or tag from the Wanderer map, for example "9-ZA4Z (241)".

### Alerts

- **Exit alerts:** a Windows notification when a new exit opens within a set number of cyno jumps
  of a watched system. Each watch has its own hull and Jump Drive Calibration level.
- **Cap move kill watch:** flag an exit and get alerts for new kills on the hole route or one
  connection off it.
- **Tray:** closing the window hides the app to the tray, which has a menu with an alerts switch
  and snooze.

### Map

- **Incursions:** drawn as olive-gold nebula clouds.
- **Kill hotspots:** systems with more than 20 kills an hour get a disc that grows from
  amber-orange to red at 100.
- **Trade hubs:** Jita, Amarr, Dodixie, Rens and Hek always show a yellow triangle and a yellow
  name.

### Interface

- **Settings dialog:** pilots, routing, map and display, the Wanderer connection, and alerts and
  tray are in one dialog in the menu bar.
- **Compact layout:** below 1200 px wide, the System and Wanderer panels move under the map.
- **Route status line:** replaces the Plan route button, since routes update automatically.
- **Route table:** columns reordered, with docking before activity and jump numbers before
  sovereignty.
- **Icon:** new app icon showing the amber route with a blue range ring.

## 1.0.0

- **Route planner:** Dotlan-style capital jump routes with fuel, cooldown and fatigue per jump.
- **Station safety:** undock "kickout" ratings for every NPC station.
- **Live data:** incursions, kills, jumps and sovereignty from ESI.
