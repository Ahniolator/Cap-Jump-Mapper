# Patch notes

Rules for every section of `CHANGELOG.md` from 1.5.2 on. They follow how Factorio and Path of
Exile publish theirs. Older sections stay as they were written.

## What Factorio and Path of Exile do

Read on 6 December 2026: Factorio's version history for 2.0.67 to 2.0.77, and Path of
Exile's 3.30.0 content update, its 3.30.0d patch and a hotfix.

- **A note is a record, not an explanation.** Each line says what is different now. Neither
  says why, how it was built or how to use it. Path of Exile keeps reasons for separate news
  posts; Factorio links each fix to its bug report.
- **One change, one line, one sentence.** Factorio: "Reduced selector combinator energy usage
  from 5kW to 1kW." Path of Exile: "Added a counter that shows how many Fates are available
  in an area." Most lines are 8 to 20 words.
- **Lines open the same way,** so a list reads as a column: "Added", "Changed", "Removed",
  "Fixed", or the thing itself followed by "now" ("Astrolabes are no longer restricted
  from...").
- **A number that changed gives both values.** "from 5kW to 1kW"; "now has 6% chance (from
  100% increased chance)".
- **A fix names what the player saw.** "Fixed that fluid could pass through frozen machines."
  "Fixed a bug where Delirium orbs could not be used on Nightmare Maps." Not the cause.
- **The same headings every time, in the same order, fixes last.** Factorio: Major Features,
  Minor Features, Changes, Bugfixes, then Modding and Scripting. Path of Exile: one heading
  per part of the game, then Bug Fixes. A heading with nothing under it is left out. A hotfix
  is a bare list.
- **Things are called what the game calls them.**
- **Small or unseen changes fold or go.** "Fixed two client crashes." Nothing about code,
  tests or tooling.
- **Only the largest release gets an introduction,** and only for its headline feature.

## Rules

### Shape

- A version is `## <version> - <date>`, then up to three headings in this order: `### New`,
  `### Changes`, `### Fixes`. A heading with nothing under it is left out. No other headings.
- **New** is something that wasn't there. **Changes** is something that works differently, has
  moved or is gone. **Fixes** is something that was wrong.
- One bullet per change, one sentence, 20 words at most. No bold lead-in, no bullets under a
  bullet, no second sentence.
- Within a heading the order is: route, map, Wanderer, contract scanner, settings, the rest.

### Wording

- A line opens with what was done (**Added**, **Changed**, **Moved**, **Renamed**,
  **Removed**, **Fixed**), or names the thing and says what it does now ("Tab now takes the
  first match", "The route is no longer remembered").
- A control is called by its label, in italics: *More options*.
- A number that changed gives both: "after 0.5 s (was 0.7 s)".
- A fix says what went wrong on screen: "Fixed the list of matches hiding ✓ and ✕." Not what
  was wrong in the code.
- No reasons, no how it was done, no how to use it. The README says how to use the app.
- One clause more is allowed when the user has to know it to carry on: "your saved route is
  cleared".

### What goes in

- Only what a user sees or does differently. Not refactors, tests, measurements, documents or
  tools.
- Changes of one kind fold into one line, with a count if it helps: "Fixed 3 errors logged
  when a dialog closed early."
- Something changed twice before a release is written once, as it ended up.
- A release with one large new feature may open with one sentence under its heading. A patch
  release never does.

### Checks

- `tests/test_updater.py` holds every section from 1.5.2 on to the shape: the three headings,
  one sentence of 20 words or fewer per bullet, no bold, no nested bullets, and an opening
  from the list or a "now" or "no longer".
- The GitHub copy keeps its pre-release mark under the heading until the release is out.
