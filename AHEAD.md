# AHEAD — next

> What the owner chose to plan, and what is under way from it: what comes next, milestones, ideas, research, spikes and proposals. Nothing enters without his decision.

## Next up

None scheduled.

## Milestones

None yet.

## Index

| ID | Title | Kind | State | Ability | Write-up |
|---|---|---|---|---|---|
| AH-001 | Keep `J K` in the folded key hint | idea | approved | AB-005 | — |

Kind: `idea`, `research`, `spike`, `proposal`, `fix`. State: `open`, `approved`, `next`, `started`, `done`, `dropped`.

Below: Items, History, How to maintain this file.

<!-- hot zone ends -->

## Items

### AH-001 Keep `J K` in the folded key hint

- **What:** the narrowest one-line key hint (`a e x y d u q`) drops `J K`; keep them there so reordering stays discoverable when the list is long.
- **Why:** offered on 2026-10-03 and not built; it extends AB-005.
- **Write-up:** none
- **Decided:** approved 2026-10-05 by the owner in the baseline review (docs/recovery/change-log.md, entry 19); it extends AB-005.

## History

| ID | Title | Kind | State | Ability | Write-up |
|---|---|---|---|---|---|

## How to maintain this file

- **An item enters on the owner's decision.** Only the owner adds or removes an
  item; an agent never writes a row and never asks him about one. When the
  owner asks for an item, it gets the next free identifier, an
  index row with state `open`, an entry under Items and, in that entry, the
  **Entered** line: the date and his words or request. A long write-up goes to
  `docs/research/` and the row links it. Widening an item that exists needs
  his decision too.
- What a session finds and will not do now is written down where the work
  keeps its record, never here, with one line in the closing report.
- **Approved:** the state becomes `approved`, and the ability gets its index
  row in `ABILITIES.md` (status `planned`) and its entry; the item names it in
  the Ability column.
- **Scheduled:** the state becomes `next` and the item joins Next up, in order.
- **Started:** the state becomes `started`, once, when the first work on the
  item starts; the row stays in the index, and the work appears in
  `ACTIVE.md`. An item that leaves Next up for a work section of `ACTIVE.md`
  goes back to `approved` until then.
- **Done:** when the work is finished, the agent that finished it sets the state
  to `done`, the entry gains its **Done** line and the row moves to History, in
  the work's own last commit. The line holds the date, how the
  work was checked, and the work's commits when they will survive the merge,
  else the work in words (the branch, the pull request); a proof in words
  alone counts. It never says whether the work is merged: a Done line on the
  default branch is merged. No step of an owner follows the merge: an agent
  moves the item in the work's own last commit.
- **A fix** is a planned repair. It names the ability it repairs, which may
  be `done` and does not change, or none (`—`).
- **Dropped:** the state becomes `dropped`, the row moves to History, and the
  entry says why and when. Identifiers are never reused.
- **Removed:** an item the owner never chose goes on his word only. Its row
  and its entry are deleted, its number stays used, and History gains one
  line: `Removed on the owner's word: AH-0xx, <YYYY-MM-DD>, "<his words>"`
  (several identifiers, or a range such as `AH-0xx to AH-0yy`, on one line).
- Milestones list the items and abilities they include and how we know they
  are reached.
- The check (`tools/check_tracking.py`) reports a kind or state outside the
  lists, an approved, next or started item without an ability (a fix aside), a
  link to nothing, a removed identifier that History does not name as removed
  on the owner's word, a new item whose entry has no Entered line with a date,
  a done item without its Done line, a Done line whose commit the default
  branch does not hold, a started item whose abilities are all done, an
  ability left in progress after all its items closed, and a row out of place.
