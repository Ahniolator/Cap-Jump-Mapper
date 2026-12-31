# UI conventions

Rules for every label, table, dialog and notification in the app. Follow them when adding or
changing anything the user sees.

## Capitalization

- Sentence case everywhere: "Fewest jumps", not "Fewest Jumps".
- A capital starts every label, every line, and every fragment that follows a separator
  (` · `, `:`, `|`) or a symbol (`⚠`, `⚑`): "Labels: Near cursor", "Route up to date · 9 jumps",
  "⚠ Incursion".
- Lowercase stays inside parentheses, after a comma, and in formulas ("Max range = ship base
  range × ...").
- Text assembled at run time goes through `capjump.text.cap()` so a fragment that lands after a
  separator still starts with a capital.

## Counts

- Use `capjump.text.plural(n, "jump")` for anything counted. Never "1 jumps" or "error(s)".

## Wording

- Don't describe what a control does when its label already says it. No intro paragraphs, no
  notes that restate a setting.
- Usage hints ("Double-click to...", "Right-click to...") go in a tooltip, not in a label.
- Tooltips show after `theme.TOOLTIP_DELAY_MS` (400 ms), set once on the app's style. A
  tooltip isn't timed by hand, except on the map, where one shows at once on hover.
- Visible explanatory text is kept only where the user can't continue without it: set-up steps
  (the Wanderer API key), warnings and errors.
- A status is one line, led by a dot in its colour (green, amber, red, or muted when off). Its
  explanation goes in the tooltip.
- Placeholders are short and capitalized: "Waypoint", "System", "Ship", "Find system".
- A field where a system's name is typed shows ✓ and ✕ at its end while it is typed in
  (`widgets.EditButtons`, in every `SystemEdit` and the *As read* name field): ✓ takes the
  name, or the first listed match for part of one, as Enter does; ✕ and Esc put back what
  was there. A click on either works with the list of matches open. Qt's clear button shows
  only while the field isn't typed in: one ✕ at a time.
- A click into a field that holds a value selects it, so typing replaces it (a second click
  puts the caret). A field a pop-up or dialog opens on has its value selected too.
- Enter and Tab both take the first listed match for part of a name (systems and ships), and
  Enter moves on when the next field is the obvious one (the origin to an empty destination,
  a new pilot's name to its skills).
- A link in a line of text (*Clear*, *Set up in Settings*, *Gate first*) is `theme.ACCENT_2`
  without an underline.
- Menu paths are written from the button: "☰ → Help → About".

## Terms

One name per thing, in every label, tooltip and message:

- **Origin**, **destination** and **waypoint** for the systems you enter. *From* and *To* only
  on small buttons. A **midpoint** is a system the planner chose.
- **Ship**, not hull, for what is selected and flown.
- **Station** for the column: it may be one you picked, so not "Best station".
- **Undock rating** for safe, questionable and kickout.
- **Kills 1h** and **Jumps 1h** in tables and panels; the tooltip says "in the last hour".
- **API key** for the Wanderer credential, as Wanderer calls it.
- **Exit** for a k-space system the chain opens into, and for leaving the app.
- **Move** for flying the route: *Start move*, *Jumped*, *End move*.
- **Kill watch** for the alerts on kills along a route's holes. Not "cap move".
- **Cynos** for a contract's trip by jump drive in the contract scanner ("Cynos to 1DQ1-A",
  "Cynos to exit"), so it isn't read as jumps through gates. With the totals home ("Cynos
  home") the trip is the one to the exit, so the exit column is *Exit* and only names it.
- **Entrance** for the system a jump freighter's or a Black Ops' last jump lands in, with a
  stargate into the destination's high-sec. **Gates** for the stargate jumps from there
  ("3 gates to Jita"): a *jump* is always by jump drive. The same word for the stargate
  before the first jump ("1 gate to Perimeter", *Gate first*).
- **Hole** for a wormhole connection on the chain; **chain** for the map's systems and holes
  together. A chain comes from the API or from a **screenshot**.

## What to show

- What the app read from a picture is shown as that picture would look (the Wanderer
  screenshot dialog), not as a table: a mistake is seen at once, and corrected where it is.

- What is on screen is what a decision hangs on; what is only interesting goes in the tooltip.
  The route summary shows jumps, fuel, travel time and fatigue, and leaves light years to the
  tooltip. An exit row shows its jumps to the destination and its holes from home, not how
  many systems are in range.
- A count nobody acts on isn't shown. Nor is a column that would hold only dashes: The
  exits' jumps to the destination are left out when the destination is Home.
- The route's warnings share one line under its totals, a few words each ("Starts in
  high-sec · Kickout dock in Tama · Refuel at T8T-RA"). The tooltip says each in full.
- What a selection shows needs no option: The selected system's jump range shows with every
  selection and goes with it.
- A note that isn't a warning is `theme.MUTED`, not amber ("size not confirmed"). Amber and ⚠
  are for what changes a decision.
- A button that can't do anything now is hidden when its row still makes sense without it
  (*Dock here*), not shown disabled. Nor is it shown looking ready: with no route, the
  buttons over the route table, the table's column headers and *Fit route* are hidden
  (`MainWindow._sync_route_tools`). A setting that changes nothing for the ship in use
  is hidden too: *Avoid incursions* shows only with a Black Ops, the one ship that can
  land in an incursion.
- What a switch that is off would change in this route is said where the route is: a
  `theme.MUTED` note after the warnings under the totals, with a link that switches it ("A gate
  to Perimeter saves 1 jump · *Gate first*"). Switched on, the same place says what it did and
  has the link back ("Gating first saves 1 jump · *Jump from Jita*"). Nothing is said when it
  would change nothing.
- `.build-tmp/clutter/measure.py` counts what every screen draws (texts, colours, repeats,
  empty columns, greyed controls) and `report.py` flags the areas: run them after a change
  that adds something to a screen.
- A highlight on the map shows while it is the subject: The exits' jump range with the
  Wanderer panel in front or a route that uses Home, the selected system's range with a
  selection. The plates at the top left say what each colour is.

## Tables

- Column order follows the route table: identity (system, sec, region), docking (the station,
  with its undock rating as a dot before the name), activity (kills), jump numbers (LY, fuel,
  cooldown, fatigue). Another table showing the same data uses the same order. A column
  sorts by what its mark means (the station column by rating, then runway).
- Rows are separated by a thin line only: no grid, no striping. Headers are small and muted,
  aligned like their column. Secondary columns (region, cooldown, fatigue) are `theme.MUTED`.
- What doesn't earn a column goes in the cell's tooltip (jumps in the last hour, sovereignty,
  stargate jumps) and in the System panel.
- A mark before a cell's text (row number, rating dot) is drawn by `widgets.PrefixDelegate`; a
  list of two-line rows (stations, Wanderer exits) by `widgets.RowDelegate`.
- Numbers are right-aligned.
- A cell shows the short form (station name only); the full text goes in the tooltip or the
  opened drop-down.
- Explain a non-obvious header with a header tooltip, not a longer header.
- A table that sorts on a header click uses `widgets.SortHeader`: it draws the sort arrow
  beside the header's text (Qt draws it on the text of a right-aligned header).
- Text that doesn't fit its cell ends in "…". It never runs under a mark or an arrow.
- A table short of room first drops the column whose content is also elsewhere (the route
  table's Region, which is in the tooltip and the System panel), and only then scrolls
  sideways.

## Alignment and spacing

- Every size comes from `ui_scale.px()` or the theme's `s()`. No literal pixel values.
- Inputs and buttons share one control box in `theme.py` (`CONTROL_PX` plus padding and border),
  so controls on a row are the same height. Don't set heights per widget. Spin boxes keep the
  native frame and are matched to the row in `_apply_ui_scale`.
- Form labels beside a one-line field are made with `widgets.form_label()`, which centres them on
  the field.
- A form with a word-wrapped label uses `QGridLayout`, not `QFormLayout`.
- The System and Wanderer panels are built on `widgets.SidePanel`: one column, where lists run
  edge to edge (so a selected row does too) and everything else is added with `add()`, which
  insets it.

## Layout

- The main window is a command bar, the map over the route sheet, and the side column. The
  map, the sheet and the column are rounded cards (`CARD_RADIUS`) apart by `CARD_GAP` on the
  window's background; a list inside a card keeps clear of its rounded corners. No group
  boxes: a section is a small muted heading (`system_panel.heading()`), in dialogs a
  `QGroupBox`, which the theme draws as a heading over a thin line.
- Controls that belong together on the command bar share one rounded box (`widgets.chip()`),
  with borderless controls inside. A chip around a drop-down opens it on a click anywhere in
  the chip (`widgets.ChipClicks`), with the list under the whole chip (`widgets.ChipCombo`).
- Decoration isn't a control: the arrows in the route box are labels, and swapping has its
  own button.
- Something that can be dragged looks like a card (`QLineEdit#stop` in the route box) with an
  open-hand cursor, and while it moves a dashed gap (`#stopslot`) shows where it will land.
- Icons are drawn by `icons.py` (line icons in the theme's colours, no image files). A button
  that shows only an icon is made with `widgets.icon_button()` and says what it does in its
  tooltip, starting with its name ("Copy route: Systems and stations as text").
- There is no menu bar: the app's one menu (File, Settings, Help) is under the ☰ button at the
  start of the command bar. Nothing goes in it that is already a button, and there are no
  keyboard shortcuts besides the standard ones of a field or dialog (Ctrl+V, Esc, Enter).
- A right-click menu holds only what a click on the same thing doesn't already do. Two
  actions that differ in one word share a submenu ("Plan route" → "From exit", "To exit",
  "From Home via exit", "To Home via exit"). What the menu is most opened for comes first: a
  route card's *Remove from route* is over Qt's text entries, and alone when the card isn't
  being typed in.
- What changes a route is set in one or two steps where the route is: the options follow the
  route box, and the kickout and incursion rules are under *More options*, not in Settings.
  Settings is for what is set once (pilots, display, Wanderer, alerts).
- A task that is done often has a way that needs no dialog (*Watch for exits* in the map's
  menu makes an exit alert with the ship and skill in use; Settings changes the details).
  `.build-tmp/usability/run.py` counts each task's steps, pointer travel and time on the real
  window: run it after a change to a flow.
- Settings that are changed rarely sit in a `widgets.Popover` under a button, not on the bar.
- The map's controls float on it (`MainWindow._place_floats`): the view at the top left, the
  search box (`widgets.SystemSearch`) and the labels at the top right, Fit route at the
  bottom right. The search box only selects: It changes nothing on the route.
- A mode that lasts (a move in progress) gets its own row under the route's totals, with
  its buttons, and hides the button that started it.
- Work the user has to wait seconds for (reading a Wanderer screenshot) runs on its own
  thread under a small pop-up that locks its window: a `widgets.ProgressRing` with the
  percentage done, the time left once it can be told ("About 6 s left"), and *Cancel*, which
  leaves everything as it was before. The pop-up isn't shown for work that is over at once.
  A line of EVE humour under the ring may change while it waits: one line, a capital first
  and "..." last, on screen at least 3 seconds, and never one that changes the pop-up's size.
- What belongs to the route is switched on the route: *Kill watch* is a switch beside the
  route's buttons, there only while the route goes through the chain.
- There is no status bar. `statusBar().showMessage()` still works: the message shows for its
  time in a small box over the bottom-left corner.
- A count on a tab is a badge (`Segmented.set_badge()`), not text in the label.
- The System and Wanderer panels are pages of one stack. A panel never calls `show()` on
  itself (it would be drawn over the page in front); `MainWindow._show_side()` brings one to
  the front.
- Labels on the map never cover one another. The route's stops, the exits and the trade
  hubs are placed together (`MapWidget._mark_boxes`, `_hub_boxes`): beside the marker where
  there is room, and where there is none a midpoint shows only its number and an exit or hub
  only its marker. The origin, destination and waypoints are always named.

## Colours

- Colours come from `theme.py`. Wanderer exits are teal (`EXIT_COLOR`); warnings are amber
  (`theme.WARN`); errors are red (`theme.BAD`); secondary text is `theme.MUTED`.
- There are dark and light themes (`theme.THEMES`; Midnight is the default). Read colours as
  `theme.NAME` when drawing, never `from .theme import NAME`, so they follow a theme switch.
- Amber as text or a line is `theme.ACCENT`; amber as a fill (a primary button, a skill box) is
  `theme.ACCENT_FILL`, with `theme.ON_ACCENT` text on it. They differ in the light themes.
- An undock rating shown as text goes through `theme.safety_text()` (it adds the symbol in
  colour-blind mode); text coloured only by a rating gets `theme.safety_prefix()` in front, and
  a legend swatch is `theme.safety_mark()`. A rating is never colour alone in that mode.
- Security status as text is `theme.sec_color()` (darker in the light themes); on the map it is
  `theme.map_sec_color()`.
- The map is a dark canvas in every theme: Inside the map use the `theme.MAP_*` colours, and
  elsewhere never them.
- A chain read from a screenshot is drawn in Wanderer's own colours (the screenshot's
  palette, `wanderer_shot.PALETTES`, with its map colour and box fill, in `chain_view.py`),
  in every theme: it stands beside a picture of Wanderer and has to look like it. What
  needs a look there is outlined in amber. The pictures Wanderer puts behind an empire's
  systems and Pochven's are drawn too (`wanderer_art`), where the screenshot has them, and
  so are what Wanderer shows from its own data: a wormhole system's statics and effect, and
  the mark over a shattered system.
- Anything that writes a colour into a widget once (rich text, item colours, cached images)
  is refreshed in `MainWindow.apply_theme`. A new one is added there, and the switch is
  checked against a fresh start in that theme: `.build-tmp/shots/shoot_themes.py <out dir>`
  compares the two pixel by pixel for every theme in parallel (a few seconds; add `--sizes`
  for screenshots at the four checked sizes).
- `tests/test_themes.py` holds every theme to Midnight's readability: Text colours at least
  4.5:1 on every background; security and disabled text no lower than Midnight's. Light themes
  go further: Text at least 14:1, secondary text 7:1, coloured text and security colours
  `theme.LIGHT_COLOUR_RATIO` (6.5:1), borders 2.5:1 on the background.

## Checking a UI change

- Look at it in screenshots at 1500×920, 1920×1040, 1280×760 and 1100×700 (the last one is the
  compact layout), plus every dialog that changed. `.build-tmp/redesign/shoot_c.py <out dir>
  [theme] --sizes` takes them with canned live and Wanderer data, including both popovers.
- Screenshot and test runs make no network calls.
