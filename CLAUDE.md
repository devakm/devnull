# CLAUDE.md — devnull (GitHub Pages site)

This file is loaded automatically into every Claude Code session in this repo.

## Commit authorship

Claude Code is a tool, not a co-author. **NEVER** add a `Co-Authored-By: Claude ...`
trailer or a `Generated with Claude Code` line to any commit message or pull-request
description. A `commit-msg` git hook strips these automatically as a backstop, but do
not write them in the first place.

## Status sources (read before writing about OOO Remastered progress)

Do not guess what is done. Read the trackers the source projects generate (local, read-only here):

| What | Machine-readable | Page |
|------|------------------|------|
| SpawnClone creatures (new creature forms) | `X:\dev\OblivionRemastered_SpawnClone\work\pub\creature-tracker.json` | `creature-tracker.html` beside it |
| ItemClone armor/weapon sets | — | `X:\dev\OblivionRemastered_ItemClone\docs\item-tracker.html` |
| MapClone zone validation | — | `X:\dev\OblivionRemastered_MapClone\docs\phase9-unify-tracker.md` |
| Everything, one page | — | OOO Hub: `X:\dev\OblivionRemastered_OOO\program\dashboard.html` |
| New in OOORF vs classic OOO 1.3.8 | `X:\dev\OblivionRemastered_OOO\work\_inv_classic\<file>.records\*.json` | — |

"New in OOORF" (badge, credit wording) is checked here, not asked: match the record's FormID index
(then EditorID) against the classic inventories. In classic = "…with inspiration from classic OOO artists.";
not in classic = new in OOORF. (User, 2026-12-05: "this is something you can check yourself by comparing to
the classic OOO ESM 1.38".)

A release's change lists (changelog, Overview "what's new", install notes) name only what differs from the
previous shipped release, checked here, not taken from dev history: compare each claim with that release's
plugin, MagicLoader strings, SyncMap and manifest (`X:\dev\OblivionRemastered_OOO\work\historical\<tag>\`,
`dist\<tag>.7z`, `manifests\<tag>.json`). A fix for a problem that appeared and was fixed during development
is not a change; a fix that came with new art is part of that art. (User, 2026-12-13: "Some of the things you
listed as changing in beta1 are off, like "the Water Golem's ability no longer makes it partly invisible",
which was already resolved before they were ever released (in alpha93).")

Creature Tracker JSON (schema 1), per creature: `stage` (recon, design, build, in_game, accepted,
parked), `readiness` (released, ready_for_release, in_progress, planning, parked), `in_release`,
`ruling` / `ruling_date`, `flags`. Rules for public pages:

- Describe a creature as in a release only when `in_release` is true. "accepted" or
  "ready_for_release" means finished but not shipped yet: say "coming", not "available".
- Use `public_blurb` for player-facing text, and only when `public` is true; every other field is
  internal (branch names, hashes, verbatim rulings never go on the site).
- Check `generated_at`. If it is older than the work you are describing, ask for a re-run
  (`python tools/gen_creature_tracker.py` in SpawnClone) instead of trusting it.

## Screenshots the user supplies

Use every screenshot the user puts in a source folder for a page, also when it is byte-identical to a
picture already on the site: the user makes such copies on purpose and may replace one later. Copy it
under its own file name; do not drop it or point it at the other copy. (User, 2026-12-13, on the Sylvan
Warsmer shot that equals the Valen card picture: "I duplicated this on purpose, so use it. Later I may
replace one of them with a different shot.")

Exception the user ruled later the same day: two shots in one section that show the same moment from
slightly different angles keep only one. (User, 2026-12-13: "The first two Sylvan Warsmer pictures here are
slightly different angles on the same paused attack, so drop one of them (just use whichever one we didn't
pick for the Valen armor listing).") So the Warsmer `attack1` shot is on the Valen card only (as
`OBR-OOO-item-Valen-Armor_M-v1-front-sunlight.jpg`); the Warsmer section keeps `attack2`. Do not add
`attack1` back to the Warsmer section on a re-sync.
