# Brief — 2026-12-05: OOORF beta1 pages

Status: **draft, started before the beta1 release.** beta1 is not tagged yet (OOO's newest tag is `alpha93`).
Update this brief when the tag and `docs/per-release/beta1.md` exist.

## Source

- `X:/dev/OblivionRemastered_OOO/docs/release-highlights/beta1.md` — **untracked in OOO** (not committed), so
  it can still change. Re-read it before building any page.
- It opens with an author TODO note (*what "beta" means for players*). The site leaves it out.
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
   Blood Golem vapour, Ice Dragon Clan tents, and the old-save camp positions.
   **Never publish** the beta1.md quirk "Whether a Gargoyle's eyes turn to stone on a corpse loaded from a save
   has not been tested." (user, 2026-12-05: "I already told you to remove this claim") — on any page.
   Gallery stays alphabetical by in-game name.
5. **New Items → New Stuff** (user ruling 2026-12-05, see "New Stuff page" below) — re-sync the item cards
   from the ItemClone tracker (rules below); new/changed cards: Heaven's Fury, Heaven's Fury Longsword, Ancient
   Mithril, Worn Iron, Durable Iron, Worn Dwemer, Shadowscale, Goblin Tribal Shields. Update the h1 and the
   "N sets · N items" line from the result.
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
`in_release: true`, `public: false` — wrong. User, 2026-12-05: *"The only creature still restricted is the one
not finished yet (Seducer), The others should get the correct status."* **Fixed 2026-12-05:** the tracker JSON (`generated_at`
2026-12-05T10:09:26) has `public: true` for all seven, so the site may use their `public_blurb`. Seducer stays `public = false`: not in beta1, do not mention.

**Creature screenshots:** `X:/dev/OblivionRemastered_SpawnClone/original/UE5_OOO_CreatureReference/`
(user, 2026-12-05). Latest per creature: SnowLeopard v16 (attack, curious, leap), TundraWolf v16 (overhead,
suspicious), ArcticBear v9 (charge), Gargoyle v16 (attack, dead, lunge), Hellhound v16 (attack, face; also
`Hellhound.mp4`), GolemBlood v11 and GolemWater v9 (attack, dead), GolemEbony/Glass/Magma/Mud v1,
GolemGold/Iron/Mithril/Silver v3, BogOgre v3 (`taunt`, `blond-charge` — the two variants; added by the user
2026-12-05). Leave out `Seducer-concept.jpg` and the three `OBR-creature-*.jpg` (vanilla creatures, not beta1).

**Dungeon and Quest pictures:** `X:/dev/OblivionRemastered_ItemClone/original/UE5_OOO_ItemsReference/`
(user, 2026-12-05: *"can be used as pictures for Dungeons and Quests since the notices and their quest dialogs
start most of the action"*). 31 shots `OBR-item-OOO-Notices-<place>-<view>.png` across Anvil, Bravil, Bruma,
Cheydinhal, the Imperial City, Skingrad and roadside spots; two Cheydinhal shots show the reading
and the quest it starts: `Cheydinhal-gate-warning` = the notice text ("Announcement to travellers and citizens
of Cheydinhal", slave trade decree), `Cheydinhal-gate-QUEST` = "Quest Added: Slavers and Smugglers". Later the user adds action shots and dungeon maps from MapRender: leave room for them.

## Classic OOO check (done 2026-12-05)

Compared the beta1 set records with classic OOO 1.3.8 (`X:/dev/OblivionRemastered_OOO/work/_inv_classic/`),
by FormID index:

| Set | In classic 1.3.8? | Credit |
|---|---|---|
| Heaven's Fury armor (004C84–8A), Longsword (007AE7), Claymore (007AE6) | yes, same names | "…with inspiration from classic OOO artists." |
| Worn Iron (001C4F–54) | yes, same names | inspiration |
| Worn Dwemer (`DwarvenBootsUsed` …, 0011EB–001213) | yes, same names | inspiration |
| Goblin Tribal Shields (038E02–08: Bloody Hand, Rock Biter, Skull Breaker, White Skin, Three Feather, Sharp Tooth, Dust Eater) | yes, same names | inspiration |
| Durable Iron (00DE28–2D) | no | new in OOORF (already listed) |
| Durable Steel (00DE2E–33) | no | new in OOORF (already badged on New Items and listed on overview since alpha92) |
| Shadowscale (00DE56–5B, 00DE67–6F) | no | new in OOORF (already listed as Ancient Harbinger) |
| Ancient Mithril (00DE71–79) | no | new in OOORF (already listed) |

Result: the new-in-OOORF list is unchanged since alpha93 except the name Ancient Harbinger → Shadowscale
(matches the user's statement).

## New Stuff page (user ruling 2026-12-05)

User, verbatim: *"Rename New Items to New Stuff and add navigation or expandable sections for Items, Creatures,
Dungeons and Quests. The old Other Stuff section can go away. Change "Items that used to look like ordinary
vanilla gear now each have a unique look." to "Many items that looked like ordinary vanilla gear in the early
alpha versions now each have a unique look inspired by classic OOO.""*

- Title, h1 and nav label on every OBR page: **New Stuff**.
- Four sections, each reachable from a section nav at the top: **Items** (the set gallery + set cards),
  **Creatures** (the seven beta1 groups + Ancient Gargoyle), **Dungeons** (camps fitted to the Remastered ground;
  Grave Ground Cave entrance), **Quests** (Path of Iron altar, stands and grave slab; the 35 wall notices).
- The "Other new content" section goes. Its cards move: Durable Iron, Shadowscale (was Ancient Harbinger) and
  Ancient Mithril into Items; Ancient Gargoyle into Creatures. Update links to `#other-new-content` (the intro
  paragraph, overview, devlog cards).
- Intro sentence replaced with the user's wording above.
- Not a changelog (user, 2026-12-05: *"The New Stuff page is not a devlog entry"*): say what the content is and
  where to find it. Path of Iron text is the user's own (start at the grave near Brindle Home; UESP link for spoilers).
- File name (approved 2026-12-05): new `new-stuff.html`; `new-Items.html` becomes a small redirect that keeps
  the `#anchor`, so the devlog and outside links keep working. Site links change to `new-stuff.html`.

### Build state (2026-12-05, branch `beta1-pages`)

Built: `new-stuff.html` (Items 45 sets · 394 items; Creatures 7 groups; Dungeons; Quests), `new-Items.html`
redirect (keeps `#anchor`), nav + links on every OBR page and the devnull home, CONTRIBUTING.md. Pictures are
web JPGs (≤1920 px; notices ≤1600 px) in `images/refs/`, `images/creatures/`, `images/quests/`. Anchors kept:
`#AncientHarbinger` (in the Shadowscale card), `#AncientGargoyle` (in the Gargoyle card). Pruned 20 images the
page no longer uses (old Ancient Gargoyle shots, Ancient Mithril / Ancient Harbinger `_DE` icons).

Open:
- **Icons:** the tracker has no beta1 icons for Ancient Mithril or Shadowscale (cells show "—"). The
  `AncientMithril_*` / `Shadowscale_*` PNGs in ItemClone are the old vanilla/Obsidian/Mehrunes icons.
- **No screenshots** of the Shadowscale armor alone (the Claymore shot shows the full armor) or of the Ancient
  Mithril weapons (the Heaven's Fury Claymore v8 shot is used; that claymore uses the Ancient Mithril Claymore).
- Path of Iron picture: `OBR-OOO-quest-PathofIron-MelusGrave-v2-pray2` (user, 2026-12-05), added.
- Creature tables show EDID / FormID / UE5 path only: OOO `release/` MagicLoader (2026-11-15) still names one
  Blood Golem summon "Flesh Golem", so per-record names wait for the beta1 tag.
- Overview prose still says Ancient Harbinger (links go to `#Shadowscale`): beta1 overview pass.

## Re-sync rules to re-apply on New Items (from earlier releases)

- In-game names only in visible text; set IDs only in the small "(<SetId> set based on <base>)" tag, anchors,
  and file names. Never "Royal" (Ancient Mithril) and, from beta1, never "Ancient Harbinger" or "Harbinger" in
  visible text (Shadowscale). Keep the set ID in the anchor if the tracker keeps it.
- One `<p class="credit">` per card, wording per the classic OOO check above; "New in OOORF" badge on Durable
  Iron, Durable Steel, Shadowscale, Ancient Mithril and the three Ancestral sets only.
- Full-body screenshot per set (latest `-shadows`, else `-sunlight`/`-front`), never cuirass close-ups.
- Drop Light of Dawn FlameTest/NoFlame rows; keep devnull's cropped steel cuirass icons; strip pipeline notes
  and the tracker's trailing `</div></body></html>`; keep the possessive set-name fixes.

## Open questions for the user

None open. Settled 2026-12-05: the beta1.md TODO line is left out (the site says "beta1" with no added
explanation unless the release notes get one); credits from the classic OOO check; New Stuff layout as ruled;
creature status per the user (all but Seducer public); rename + redirect approved.

## Update 2026-12-13: beta1 additions since 2026-12-05

The OOO gather (2026-12-13) staged 10 more paks for beta1; `release-highlights/beta1.md` (still untracked in OOO)
now lists them. `release.py` has not run: no tag, archive, size, file lists or date yet.

Built on `beta1-pages`:
- **New Stuff:** six creature cards (Jaguar, Snow Mountain Lion, Shadow Wolf, Frost Titan, Shivering Isles
  Wisps, Dead Citizen of Passwall), alphabetical with the other seven; records from the staged release SyncMap
  (standard = Deluxe), in-game names from the release MagicLoader `_CREA.json`; the user's screenshots from
  SpawnClone `original/UE5_OOO_CreatureReference` (Jaguar v3, Frost Titan v2, the others v1). Valen and Heavy
  Valen card (ItemClone tracker set `Valen`, 12 ARMO; classic OOO Braided/Heavy Braided = inspiration credit);
  Valen picture (card and New Stuff and overview gallery tiles) = the user's front shot
  `OBR-OOO-item-Valen-Armor_M-v1-front-sunlight` from ItemClone `original/UE5_OOO_ArmorReference`, as JPG in
  `images/refs/` (2026-12-13); the two profile shots are not used, because no set card shows extra views.
  Items 46 sets · 406 items. Ice Dragon Clan Camp quirk removed (camp confirmed in game 2026-12-06).
- **Overview:** beta1 section (13 creature groups, Valen, Arctic Wolves and Ice Dragon Clan camps, NPC
  navigation, road fix), quirk removed; New-in-OOORF list says Shadowscale; item gallery gains the nine beta1
  sets it lacked.
- **Home, devnull home, changelog, install:** beta1 sections with TODO-BETA1 placeholders.
- **Devlog draft:** new milestones for the creatures, Valen, Ice Dragon Clan Camp and NPC travel (review gate;
  not on `devlog.html`).

Creature status: SpawnClone `main:docs/creatures.toml` has `public = false` and no `public_blurb` for all six
new groups (the tracker JSON of 2026-12-13T07:15 does not list them yet). Built on the 2026-12-05 ruling
("The only creature still restricted is the one not finished yet (Seducer)"); user to confirm. Seducer: not
in beta1, not mentioned.

### TODO-BETA1 placeholders (`git grep -n TODO-BETA1 -- docs`)

| Placeholder | Pages | Fill from |
|---|---|---|
| `TODO-BETA1-tag` | OBR index (Latest, release list), changelog Download, install, devnull home | the release tag |
| `TODO-BETA1-archive-name`, `-file-count`, `-archive-size` | OBR index Latest | `per-release/beta1.md` / manifest |
| `TODO-BETA1-install-type` | OBR index, install | release notes (full install over alpha93?) |
| `TODO-BETA1-date` | devnull home announcement | release date |
| `TODO-BETA1-counts`, `TODO-BETA1-file-lists`, SyncMap/ESP comment | changelog beta1 | `per-release/beta1.md` |
| Begone fix comment | changelog beta1 | highlights, when the fix lands |
| Camp navmesh / ground-paint comment | changelog and overview camps | highlights, when the fixes land |
| (devlog draft) `[TODO: release date]` | `notes/devlog-beta1-draft.md` | release date |

## Requests to other projects (send when the user approves)

- **ItemClone:** regenerate `docs/item-tracker.html` + `item-tracker-assets/` at the beta1 build; emit the
  beta1 inventory icons for Ancient Mithril and Shadowscale (the tracker cards show "—"); report any beta1 set
  without an icon or screenshot.
- **SpawnClone:** `public` flags done 2026-12-05. Re-run the tracker after beta1 is tagged.
  2026-12-13: on the user's yes, set `public = true`, a `public_blurb` and `in_release` for leopard,
  snowmountainlion, warg, wisps, frosttitan and passwallhuman in `docs/creatures.toml`, then re-run
  `tools/gen_creature_tracker.py` (the JSON of 2026-12-13T07:15 lacks the six).
- **OOO:** commit `release-highlights/beta1.md` and write `per-release/beta1.md` at the tag.
