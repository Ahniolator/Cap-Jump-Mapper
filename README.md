# Capital Jump Planner

**Built by wormholers, for wormholers.**

A jump planner for capitals, Black Ops, and jump freighters that gives you the route, the fuel,
the fatigue and a safe station at every stop. Connect your Wanderer map and it also finds every
exit your chain opens into that your capital can fit through, and plans the jumps from there.

[**Download for Windows**](https://github.com/Ahniolator/Cap-Jump-Mapper/releases/latest) · Free ·
Nothing to install · Updates itself

> **Pre-release:** Parts marked `Changed in 1.5.6` are in a version that isn't on the
> Releases page yet. The download is 1.5.5.

![The Wanderer panel listing the exits a Rhea can use, with jump range rings drawn from each exit on the map](docs/screenshot.png)

## What makes it different

- **Your chain, in jump range.** Every k-space exit your chain opens into, checked hole by hole
  against your ship, with a jump range ring drawn from each one. Mass-reduced and end-of-life
  holes are flagged. Your chain is re-read every minute.
- **Routes all the way home.** Type *Home* as your destination (or origin) and it picks the
  exit that gets you there in the fewest jumps, then lists the holes from that exit home.
- **An alert when the right exit opens.** Watch your staging systems and get a Windows
  notification when a new exit opens within a set number of jumps of one, even with the window
  closed to the tray.
- **A kill watch for cap moves.** Switch on *Kill watch* on a route through your chain and get
  an alert for every kill on its holes.
- **The move, jump by jump.** *Start move* puts the next system on your clipboard and counts
  down each cooldown, with a notification when it ends.
- **Contracts priced to your door.** Screenshot EVE's contract search and paste it in. Every ship
  is ranked by its price plus the fuel to fly it to your destination or home.
- **Undocks you can trust.** Every stop comes with the best station to dock in, rated safe,
  questionable or kickout.
- **Trouble on the map.** Live incursions and kill hotspots, and routes that steer around
  incursions.

Wanderer is optional. Without it, you still get a complete jump planner: fewest jumps or least
fuel, with fuel, cooldown and fatigue for every jump.

**Works with Dotlan.** Paste a Dotlan jump or range link to load its route and ship, and open
any route on Dotlan in one click. Fuel is worked out the same way, so the numbers match.

## Get started

1. **Download and run.** Get `CapitalJumpPlanner.exe` from the
   [latest release](https://github.com/Ahniolator/Cap-Jump-Mapper/releases/latest). It needs
   Windows 10 or 11, and there's nothing to install.
2. **Set up your pilot.** On first start, enter a name, your jump skills and the ship you fly
   most. A short tour of the window follows.
3. **Plan a route.** Type a system in each card of the route box at the top, or paste a Dotlan
   link.
4. **Connect Wanderer (optional).** See [Wanderer](#wanderer) below. Then type *Home* in the
   route box to plan a trip home or out of home.

## Wanderer

**Setup:** in Wanderer, open your map's *Settings* → *Public Api*, press *Generate* and copy the
key. Then paste your server, map name and key into ☰ → Settings → Wanderer. The key is stored
encrypted on your computer.

- **No API key?** Copy a screenshot of your Wanderer map and press *Read a screenshot* in the
  Wanderer panel. The chain shows as it was read, drawn like your map, with what needs a look
  in amber: click a system or a line to correct it, right-click the home system if no Home was
  found, then press *Use chain*. The chain is as old as its screenshot, so read another before
  a move. Kill watch needs the API key.
- **API or screenshot:** with the API key set up, the *API* | *Screenshot* toggle at the top of
  the Wanderer panel shows which chain is used. *Screenshot* reads one in place of the API's,
  for a chain the API doesn't have yet; *API* goes back.
- **Exits:** your chain starts from systems with the **Home** status. An exit is listed only if
  every hole on the way is big enough for your ship. Each exit shows how many jumps it is from
  your destination and how many holes it is from home; point at it for the hole size and the
  rest. The exits' jump range shows on the map while the Wanderer tab is open or the route
  uses Home.
- **Home in the route box:** use *Home* as the origin or destination. The exit with the fewest
  jumps wins; at the same jumps, a chain without warnings, then the one with the fewest holes.
  The holes show in the route table after the exit (or before it, leaving home), and the route
  is planned again when your chain changes. To go through a particular exit, put it next to
  *Home* in the route box, or right-click it, in the Wanderer panel or on the map, and choose
  *Plan route* → *From Home via exit* or *To Home via exit*. In the panel, *From exit* and
  *To exit* make the exit itself the origin or destination.
- **Ship rules:** titans and supercarriers can't use wormholes. Exits into high-sec are only
  listed for jump freighters and Black Ops.
- **Wormholes between k-space systems:** a hole on your Wanderer map that joins two k-space
  systems shows on the map as a teal arc, if your ship fits through it.
- **Exit alerts:** right-click a system on the map and choose *Watch for exits* to be told
  when an exit opens within 2 jumps of it for the ship and skills in use. ☰ → Settings →
  Alerts & tray lists the watched systems, each with its own ship, skills and number of jumps.
  All the exits that open in one refresh come in one notification.
- **Kill watch:** a route that uses Home has a *Kill watch* switch over its table. You get an
  alert for any kill on the holes between home and the route's exit, or one hole off them. The
  watch follows the route to another exit, and stays on until you switch it off or press
  *Clear* in the Wanderer panel. This uses your Wanderer server's kill data.

## Contract scanner

1. In EVE, search contracts for a ship, such as "Rhea", and take a screenshot of the results.
   The column headers must be in it, and the client must be in English.
2. Click *Scan contracts* at the bottom of the side panel and press Ctrl+V.

Every contract is listed with its price, the cynos to your destination, fuel cost and total,
cheapest first. If you use Wanderer, switch on *Home* to price the trip home instead, through
the exit with the fewest cynos, which is then named in the *Exit* column.
Values the app isn't sure it read correctly are shown in amber; double-click one to correct it.
A double-click on a contract, or *Plan route*, loads its trip.

The screenshot is read on your computer and is never saved or sent anywhere.

## Planning a route

- **Route box:** type the origin and press Enter, and the destination is next: no mouse in
  between. Enter or Tab takes the first match for part of a name. A click on a card selects its
  name, so typing replaces it. *+ Waypoint* adds a new destination, as in EVE, and the old
  destination becomes a waypoint. Drag a card to reorder it, right-click it to remove it, and
  use the ↔ button to reverse the route. The red ⛔ button before it clears the route. The app
  starts with an empty route each time.
- **Map:** right-click a system to set it as the origin, destination or a waypoint.
- **Dotlan links:** paste a Dotlan jump or range link into the route box to load its route and
  ship. The app shows what the link contains before anything changes.
- `Changed in 1.5.6` **Optimize:** *Fewest jumps* or *Least fuel*. **Midpoints:** *Any midpoint*, *Prefer stations*
  or *Stations only*. Midpoints with fewer kills and jumps in the last hour are preferred, but
  never at the cost of an extra jump. Every kill counts: of two midpoints alike, the one
  with fewer is taken.
- **More options** (the sliders button): the fatigue you already have and whether kickout
  stations are used. With a Black Ops ship, also whether midpoints keep out of incursions.
- `Changed in 1.5.6` **Gate before first jump:** with a jump freighter or a Black Ops ship that starts in high-sec, the
  first jump can be made from the system one stargate away when that saves a jump (Jita by gate to
  Perimeter, and the jumps from there). It is off until you switch it on under *More options*. When
  a gate would save a jump, a note under the route's totals says so: *Gate first* in that note
  switches it on, and *Jump from* the origin switches it back. The gate stays in high-sec and keeps
  out of a kill hotspot; of two systems to gate to, the one with fewer kills is taken. Routes
  that use Home have none.
- `Changed in 1.5.6` **High-sec destinations:** with a jump freighter or a Black Ops ship the destination can be in
  high-sec. The last jump lands at an entrance, a system with a stargate into that high-sec, and the
  route shows the gates from there to the destination. The entrance is picked for safety first (its
  dock, its kills in the last hour, and the kills on the way to it and on the gates behind it),
  then for its gates and jumps together: one more jump is taken only when it saves at least 5
  gates. A waypoint with a gate into that high-sec is the entrance used.
- **Alternative midpoints:** double-click a row in the table to see every other system that
  works as that jump, and the fuel each one adds or saves.
- **Warnings:** a high-sec origin, a kickout dock, risky holes and a route that needs more
  fuel than your fuel bay holds show on one line over the table, with where to refuel. Point
  at the line for the details.
- Use the buttons over the table to copy the route as text, open it on Dotlan or start a move.

## Flying the route

*Start move* (the ▷ button over the table) steps through the route one jump at a time. The next
system is selected, with its stations in the System panel, and its name is copied to your
clipboard. Press *Jumped* after each jump: its cooldown counts down, and you get a notification
when it ends if the app isn't in front. The times are the route table's estimates.

## The route table

Each row is one jump: the system, the station to dock at, kills in the last hour, and the jump's
light years, fuel, cooldown and fatigue. The dot before a station is its undock rating:

- **Green (Safe):** you stay within docking range after you undock.
- **Amber (Questionable):** you may not stay within docking range.
- **Red (Kickout):** undocking leaves you outside docking range.

Click a station to choose a different one, or click a system to see all its stations in the
System panel. The app remembers your choice. With nothing selected, the System panel shows your
destination.

## The map

Scroll to zoom, drag to pan, and hover over a system for its details. Click a system to select
it: its stations show in the System panel, and every system within jump range is highlighted.
*Find system* at the top of the map selects one by name. Incursions show as gold clouds. Only
covert cynos can be lit in them, so for every ship but a Black Ops they are never a midpoint
and are left out of a jump range, and a route you send into one warns you. Systems with more
than 20 kills in the last hour get a disc that turns from orange to red as the kills rise. Live
data refreshes every 30 minutes; click the *Live* mark at the top right to refresh it now.

## Settings

☰ → Settings holds your pilots and their jump skills, seven light and dark themes, a
colour-blind mode, the interface size, Wanderer, and alerts.

## Privacy

The app only contacts EVE's public API, your Wanderer server, GitHub (to check for updates), and
Fuzzwork and jambeeno when you choose ☰ → File → Update static data. It sends nothing about you
or your characters. Your settings are kept in `%LOCALAPPDATA%\CapitalJumpPlanner`.

## Troubleshooting

- **The app won't start:** the drive Windows uses for temporary files needs about 140 MB free.
- **After an EVE expansion:** choose ☰ → File → *Update static data*.
- **Something went wrong:** use *Copy error report* in ☰ → Help → About and send it to the
  developer. Your Windows user name is removed from the report.

## How the numbers work

- **Jump range** is the ship's base range × (1 + 0.2 × Jump Drive Calibration level).
- **Fuel** includes Jump Fuel Conservation and ship bonuses, rounded per jump as Dotlan does.
  Jump Drive Economizer modules aren't counted.
- You can jump out of high-sec but not into it, nor into Pochven, Zarzakh or Jove regions.
- **Fatigue, cooldown and travel time** are estimates that assume you jump as soon as each cooldown ends.

## Credits

Map and ship data is from CCP's Static Data Export, via [Fuzzwork](https://www.fuzzwork.co.uk/dump/).
Live data is from [ESI](https://esi.evetech.net/). Undock ratings are from
[Jambe's EVE Kickout Station Guide](https://jambeeno.com/sta) by Jambe N'det
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), based on Larenon en Marland's Station
Cyno Placement Guide, and applied to every NPC station of each type. The contract reader uses
[RapidOCR](https://github.com/RapidAI/RapidOCR) and [ONNX Runtime](https://github.com/microsoft/onnxruntime).

© 2014 CCP hf. All rights reserved. "EVE", "EVE Online", "CCP", and all related logos and images
are trademarks or registered trademarks of CCP hf., now Fenris Creations ehf.
Capital Jump Planner is not made, endorsed or supported by CCP or Fenris Creations.
