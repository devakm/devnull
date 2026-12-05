# Brief — 2026-12-05: OOORF beta1 pages

Status: **draft, started before the beta1 release.** beta1 is not tagged yet (OOO's newest tag is `alpha93`).
Update this brief when the tag and `docs/per-release/beta1.md` exist.

## Source

- `X:/dev/OblivionRemastered_OOO/docs/release-highlights/beta1.md` — **untracked in OOO** (not committed), so
  it can still change. Re-read it before building any page.
- It opens with an author TODO: *what "beta" means for players*. The home page and changelog intro wait on
  that text. Do not write it for the author.
- Status sources (devnull `CLAUDE.md`): SpawnClone Creature Tracker JSON, ItemClone `docs/item-tracker.html`.

## What beta1 adds (from the highlights)

| Section | Content | Site page(s) |
|---|---|---|
| New creature art | 7 groups: Snow Leopards, Ice wolves, Polar bears, Gargoyles, Hell Hounds, Golems (10 materials, summons included), Bog Ogres (2 variants). Gargoyle stone-skin ability removed (11 records); Water Golem no longer partly invisible; Blood Golem name fixed (was Flesh Golem); Greater Hell Hound name shows. 2 known quirks. | changelog, overview, home; a creature section is new (see Q3) |
| New armor and weapon sets | Heaven's Fury armor (6), Ancient Mithril weapons (9, first own look), Worn Iron / Durable Iron / Worn Dwemer armor (6 each), Shadowscale armor (6) + weapons (9) — renamed from Ancient Harbinger, Heaven's Fury Longsword, Goblin Tribal Shields (7) | New Items, overview, changelog |
| Improvements to existing sets | Ground models for 32 armor sets; Ayleid/Obsidian/Light of Dawn weapons keep full detail up close; Elven Night/Sky/Eldar grime removed + helmets fit Khajiit; Ancestral gauntlet trim | changelog, New Items card notes |
| Quest objects | Path of Iron altar swords, armor stands, Vena's grave slab; 35 wall notices sit flat (all checked in game) | changelog, overview |
| Camps | West Kvatch, Strid River moved onto Remastered ground; campfires burn at 5 camps; ground under tents; Grave Ground Cave rock moved. 2 known quirks. | changelog, overview (known issues) |

## Pages to build (on branch `beta1-pages`)

1. **index.html** — beta1 as current release; download/version line; "beta" text from the author's TODO.
2. **changelog.html** — beta1 section from the highlights, in plain literal wording (no metaphor). Keep both
   "Known quirks" lists.
3. **install.html** — only if the beta1 per-release notes change files, patches or requirements. Unknown until tag.
4. **overview.html** — New-in-OOORF list: rename Ancient Harbinger → **Shadowscale**; known issues gain the
   Blood Golem vapour, untested Gargoyle corpse eyes, Ice Dragon Clan tents, and the old-save camp positions.
   Gallery stays alphabetical by in-game name.
5. **new-Items.html** — re-sync from the ItemClone tracker (rules below); new/changed cards:
   Heaven's Fury, Heaven's Fury Longsword, Ancient Mithril, Worn Iron, Durable Iron, Worn Dwemer,
   Shadowscale, Goblin Tribal Shields. Update the h1 and "N sets · N items" line from the result.
6. **devlog.html** — beta1 section via the usual draft gate (`notes/devlog-beta1-draft.md`) → user review → build.
7. **spawn-danger** — add beta1 data with `scripts/add_spawn_danger_release.py` if RAX produces it.

Verify every build: `python scripts/check_devlog_anchors.py docs/OOO/OBR/devlog.html`, `pytest`,
the `check_obr_markers.py` pre-commit guard, div balance and one `</html>` on New Items. Stage locally, user
reviews the built pages, then merge (no-ff) and push on the user's word.

## Tracker state found 2026-12-05

**ItemClone `docs/item-tracker.html`** already has cards for `HeavensFury`, `HeavensFuryLongsword`,
`HeavensFuryActivators`, `AncientMithril`, `WornIron`, `DurableIron`, `WornDwemer`, `Shadowscale`,
`GoblinTribalShields`. Not yet checked: icons and screenshots for each, and whether the standard/Deluxe path
columns match the beta1 text ("with or without the Deluxe Edition patch" — both installs now use the new models).
`HeavensFuryActivators` (the Path of Iron altar/stand objects) is not an item set: leave it off New Items
unless the user decides otherwise.

**SpawnClone Creature Tracker JSON** (`generated_at` 2026-11-28T12:34:19): Snow Leopard, Tundra Wolf,
Arctic Bear, Gargoyle, Hell Hound, Golems, Bog Ogre — all `stage: accepted`, `readiness: released`,
`in_release: true`, but **`public: false`** for all seven. Under devnull `CLAUDE.md`, `public_blurb` may be used
only when `public` is true, so the site cannot use the blurbs yet. The beta1 highlights carry the same text.
Seducer is `design` / `planning`: not in beta1, do not mention.

## Re-sync rules to re-apply on New Items (from earlier releases)

- In-game names only in visible text; set IDs only in the small "(<SetId> set based on <base>)" tag, anchors,
  and file names. Never "Royal" (Ancient Mithril) and, from beta1, never "Ancient Harbinger" or "Harbinger" in
  visible text (Shadowscale). Keep the set ID in the anchor if the tracker keeps it.
- One `<p class="credit">` per card. Heaven's Fury, Shadowscale, Ancient Mithril, Goblin Tribal Shields,
  Worn/Durable Iron, Worn Dwemer: credit wording and "New in OOORF" badge per set — see Q2.
- Full-body screenshot per set (latest `-shadows`, else `-sunlight`/`-front`), never cuirass close-ups.
- Drop Light of Dawn FlameTest/NoFlame rows; keep devnull's cropped steel cuirass icons; strip pipeline notes
  and the tracker's trailing `</div></body></html>`; keep the possessive set-name fixes.

## Open questions for the user

1. **"Beta" text.** The author TODO in beta1.md: will you write it there, or give it here?
2. **Credits and badges for the new sets.** Which of Heaven's Fury, Shadowscale, Goblin Tribal Shields,
   Worn Iron, Worn Dwemer are new in OOORF (badge + "New armor set created by devakm.") and which existed in
   classic OOO ("…with inspiration from classic OOO artists.")? Durable Iron, Ancient Mithril and Shadowscale
   (as Ancient Harbinger) are already listed as new in OOORF.
3. **Creatures on the site.** New Items has had only the Ancient Gargoyle card. Do the seven creature groups go
   on New Items (a creature section), on overview only, or on a new page? Screenshots: SpawnClone `work/pub`
   holds no creature images; where are the in-game shots (`original/UE5_OOO_Enemies/` in ItemClone has had them)?
4. **Creature `public` flag.** Set `public: true` in SpawnClone for the seven (a SpawnClone session), or write
   creature text on the site from the beta1 highlights alone?

## Requests to other projects (send when the user approves)

- **ItemClone:** regenerate `docs/item-tracker.html` + `item-tracker-assets/` at the beta1 build; report any
  beta1 set without an icon or screenshot; decode the Deluxe Shadowscale armor icons if they still differ.
- **SpawnClone:** re-run `python tools/gen_creature_tracker.py` after beta1 is tagged; set `public` per Q4.
- **OOO:** commit `release-highlights/beta1.md` and write `per-release/beta1.md` at the tag.
