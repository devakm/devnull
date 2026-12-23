# DRAFT: devlog section for beta1 (for review, not published)

Target: `docs/OOO/OBR/devlog.html`, a new `<section id="beta1">` above `alpha93`, in the same format
(intro paragraph, arc cards, dated milestones). Nothing here is on the site yet.

Image paths are the source files (the user's in-game screenshots). They would need copying into
`docs/OOO/OBR/images/refs/` (or `images/creatures/`) at publish time. Icons are in
`X:\dev\OblivionRemastered_ItemClone\docs\item-tracker-assets\`; the site already copies these to
`images/item-tracker-assets/`.

---

## beta1 — [TODO: month] 2026

### Intro paragraph

beta1 was released on TODO-BETA1-date. It gives thirteen groups of OOO creatures their own look in place
of a borrowed vanilla creature: Snow Leopards, Tundra Wolves, Arctic Bears, Gargoyles, Hell Hounds, ten
kinds of golem, Bog Ogres, Jaguars, Snow Mountain Lions, Shadow Wolves, Frost Titans, the Shivering Isles
wisps and the Dead Citizens of Passwall. It adds the Heaven's Fury armor, the Ancient Mithril weapons,
the Heaven's Fury Longsword, the Shadowscale armor and weapons (called Ancient Harbinger in alpha93), the
Worn Iron, Durable Iron and Worn Dwemer armor, the seven Goblin Tribal Shields and the Valen and Heavy
Valen armor. Weapons keep their full detail up close, armor dropped on the ground shows its own set's
model, the Path of Iron quest objects and OOO's 35 wall notices stay in place, and snow covers the tents
of the four Skyrim bandit camps. The landscape is changed at ten camps, so that they fit the Remastered
ground. All 17 OOO dungeons are rebuilt. The base game has a bug that stops NPCs at interior doors a mod
adds; in OOO's dungeons they now open the doors and gates, and they walk around OOO's furniture. New
navigation data lets NPCs walk around OOO objects in Tamriel too, and the Smoke Hole rangers follow new
road points to an Oblivion gate. RAX fixes another base-game bug, in how NPCs put on clothing and armor:
NPCs woken by combat no longer fight without their cuirass, and NPCs show the cuirass they wear instead
of a shirt.

### Arc cards

1. **Creatures with their own look** — anchor `a-b1-creatures` (points at milestone 2026-11-04, the arctic coats)
   OOO creatures that borrowed a vanilla creature's model now have their own. In one week, from
   2026-11-01 to 2026-11-07, seven groups were made and accepted in game: three arctic coats,
   gargoyles with horns and a stone hide, Hell Hounds wrapped in fire, ten golems on two atronach
   bodies, and Bog Ogres.

2. **Heaven's Fury and the Path of Iron** — anchor `a-b1-heavensfury` (points at milestone 2026-11-06)
   The Heaven's Fury armor, the nine Ancient Mithril weapons in the same style and the Heaven's Fury
   Longsword were built from 2026-11-05 to 2026-11-08. The quest objects of the Path of Iron
   followed: the two swords stand upright in the altar, and Vena's grave slab matches her
   gravestone.

3. **Shadowscale** — anchor `a-b1-shadowscale` (points at milestone 2026-11-14)
   The set called Ancient Harbinger in alpha93 became Shadowscale: black armor and weapons with
   blood-red glowing gems, with or without the Deluxe Edition patch. The name ties it to the
   Shadowscales of the Dark Brotherhood, and a letter in the Cheydinhal Sanctuary starts a hidden
   search for the set. The armor was completed in five days. The weapons took two weeks, most of it
   on the glow in sunlight, see-through gaps in the warhammer and gems that changed shape at a short
   distance.

4. **Worn, durable and tribal** — anchor `a-b1-tiers` (points at milestone 2026-11-02)
   Worn Iron, Durable Iron and Worn Dwemer armor, which used the plain Iron and Dwarven armor in
   alpha93, now have their own look. The seven OOO Goblin Tribal Shields, which used the leather
   shield, now carry their tribes' paint.

5. **Full detail up close** — anchor `a-b1-detail` (points at milestone 2026-11-29)
   The game swaps each weapon to a low-detail backup model at a short distance, so gems and
   patterns changed shape in the player's hand. The backup is now a full-detail copy on every new
   weapon set and on the Ayleid, Obsidian and Light of Dawn weapons. Armor dropped on the ground now
   shows its own set's model.

6. **The wall notices** — anchor `a-b1-notices` (points at milestone 2026-11-24)
   OOO's posted notices fell off their walls, because OOO gave them the form of a loose item. They
   now stay on their walls, open in the reader, and carry an Imperial Notice header.

7. **The camps** — anchor `a-b1-camps` (points at milestone 2026-11-15)
   The Remastered ground does not follow the ground OOO shaped for its camps. Camps were moved onto
   the Remastered ground, the campfires burn, and at six camps the grass under the tents
   is gone. At Ice Dragon Clan Camp two tents on steep ground were moved to flatter ground, the
   snow under the tents was melted, and the clan members no longer appear inside a tent or half
   buried beside the fire.

8. **More creatures with their own look** — anchor `a-b1-creatures2` (points at milestone 2026-12-11, Snow Mountain Lions and Shadow Wolves)
   From 2026-12-10 to 2026-12-12 six more groups were made and accepted in game: Jaguars, Snow
   Mountain Lions and Shadow Wolves with new coats, the eight families of Shivering Isles wisps in
   their classic colors, each with its own death burst and corpse, the Frost Titans on the Minotaur
   Lord body, and the Dead Citizens of Passwall, who appear in the game again.

9. **NPC travel** — anchor `a-b1-travel` (points at milestone 2026-12-06, NPCs walk around OOO objects)
   The game's navigation data does not include the objects OOO adds to Tamriel, so NPCs walked into
   them and stopped. The data under OOO objects was rebuilt: the Arctic Wolves' clan members patrol
   their camp and find their beds, and the Smoke Hole rangers walk through theirs instead of over the
   tents. On their trip to an Oblivion gate the Smoke Hole rangers went west toward Anvil
   and ran in circles there; new road points now lead them to the gate.

10. **The dungeons** — anchor `a-b1-dungeons` (points at milestone 2026-12-20, NPCs open the doors)
   NPCs stopped at the inner doors and gates of OOO's dungeons, because of a base-game bug with interior doors that a mod adds. All 17 dungeons were rebuilt with matching objects. The way out of Rosulas, the
   entrance of Cehani, the places where Sylvan enemies start, and the campfires and bedrolls in the smugglers'
   caves were fixed in the same week, and NPCs now walk around the benches, crates and fires that OOO adds.

### Milestones

#### 2026-11-02 — Worn Iron and Durable Iron  (id `a-b1-tiers`)

Worn Iron and Durable Iron used the plain Iron armor in alpha93. Worn Iron got rust and grimy brown
cloth; after the first in-game look, the rust was changed to a tarnish on the
metal. Durable Iron got navy cloth, the blue of Durable Steel, dark oxblood leather and smoother
plate. Worn Iron was confirmed in game on 2026-11-01, and Durable Iron on 2026-11-02 after fixes to
the cuirass skirt edging, the greaves' shine and the cloth on the gauntlets.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-WornIron_M-v5-front-sunlight.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-DurableIron-Armor_M-v7-front-sunlight.png`
- Icons: `WornIron_Cuirass.png`, `WornIron_Helmet.png`, `DurableIron_Cuirass.png`, `DurableIron_Shield.png`
- New Stuff: `#WornIron`, `#DurableIron`

#### 2026-11-04 — Snow Leopards, Tundra Wolves and Arctic Bears  (id `a-b1-creatures`)

OOO's Snow Leopards borrowed the mountain lion, its Tundra Wolves the vanilla dog, and its Arctic Bears
the brown bear. The Snow Leopard got a spotted white coat, first seen in game on 2026-11-01; the
Tundra Wolves became real wolves, cloned from the vanilla wolf, with a white winter coat; the Arctic
Bears got a cream coat, after work on dark patches that showed under the fur. All three were
accepted in game on 2026-11-04.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-SnowLeopard-v16-leap.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-TundraWolf-v16-suspicious.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-ArcticBear-v9-charge.png`
- Icons: none
- New Stuff: `#SnowLeopard`, `#TundraWolf`, `#ArcticBear`

#### 2026-11-04 — Worn Dwemer

Worn Dwemer used the plain Dwarven armor in alpha93. The metal now takes the tarnish pattern that
the vanilla Dwarven texture already holds, the blue cloth is a near-black blue, and the magenta is a
dull maroon. Vanilla Dwarven armor is unchanged. The set was confirmed in game on 2026-11-04.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-WornDwemer_M-v1-front-sunlight-near.png`
- Icons: `WornDwemer_Cuirass.png`, `WornDwemer_Helmet.png`
- New Stuff: `#WornDwemer`

#### 2026-11-05 — Gargoyles

Gargoyles used the imp model. They now have horns, taken from the Xivilai model, a stone hide with
stone teeth and glowing red eyes. The old stone-skin ability came off the 11 Gargoyle records,
because it laid a marble effect over the new hide. Because gems are the main Gargoyle loot, the
eyes now turn to stone when a Gargoyle dies, so that the corpse looks like its eye gems were taken.
This was accepted in game on 2026-11-05.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Gargoyle-v16-attack.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Gargoyle-v16-dead.png`
- Icons: none
- New Stuff: `#Gargoyle`

#### 2026-11-05 — Hell Hounds

Hell Hounds used the dog model. They now use an undead hound body with the Flame Atronach's fire on
it. The first build showed the fire in sharp geometric shapes; the edges were made soft and ragged.
Flames were then added to the eye sockets. This was accepted in game on 2026-11-05, and the Greater
Hell Hounds were given the same look the same day.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Hellhound-v16-face.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Hellhound-v16-attack.png`
- Icons: none
- New Stuff: `#HellHound`

#### 2026-11-06 — Heaven's Fury armor  (id `a-b1-heavensfury`)

In alpha93 Heaven's Fury used the Deluxe Edition models with the Deluxe patch and borrowed light
armor without it. It is now its own set: a darker Armor of Order toward the tone of the Knights of the
Nine Crusader armor, with darker red cloth and grey trousers. Melus Petilius keeps his own look. The
armor was confirmed in game on 2026-11-06, and its inventory icons were recolored to match on
2026-11-07.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-HeavensFury-Armor-v5-sunlight-profile-near.png` (full body alternative: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-HeavensFury-Armor_F-v1-interior-front.png`)
- Icons: `HeavensFury_Cuirass.png`, `HeavensFury_Helmet.png`, `HeavensFury_Shield.png`
- New Stuff: `#HeavensFury`

#### 2026-11-07 — Ancient Mithril weapons

The nine Ancient Mithril weapons used the Deluxe Edition Order weapons, or iron and steel weapons
without the Deluxe patch. They now match the Heaven's Fury armor, with glowing gems and red dragon
eyes on the mace, war axe, warhammer and battle axe. The war axe first showed with no texture,
because its mesh spells the material slot differently from the other weapons; it was fixed. The
Heaven's Fury Claymore uses the Ancient Mithril Claymore. The set was confirmed in game on
2026-11-07, and its icons were recolored the same day.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-HeavensFury-Claymore-v8-sunlight-profile-near.png` (the Heaven's Fury Claymore, which is the Ancient Mithril Claymore; no other Ancient Mithril screenshot was found)
- Icons: `AncientMithril_Mace.png`, `AncientMithril_WarAxe.png`, `AncientMithril_Warhammer.png`, `AncientMithril_Claymore.png`, `AncientMithril_Bow.png`
- New Stuff: `#AncientMithril`

#### 2026-11-07 — Golems and Bog Ogres

OOO's golems all shared one body. Iron, Silver, Gold and Mithril golems now use the Storm Atronach
body in their own metals, and Glass, Ebony, Magma and Mud golems follow on the same body; both groups
were approved in game on 2026-11-06. Blood and Water golems use the Frost Atronach body, with red and
blue glowing eyes, and leave a blood pool or a puddle when they die. The Water Golem's ability no
longer makes it partly invisible. The golems were completed and the Bog Ogres approved in game on
2026-11-07; the Bog Ogres have green skin and two variants, blonde and brunette.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-GolemIron-v3-rage.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-GolemGold-v3-threaten.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-GolemMagma-v1-rage.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-GolemBlood-v11-attack.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-GolemWater-v9-attack.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-BogOgre-v3-blond-charge.png` (other golems: GolemSilver-v3, GolemMithril-v3, GolemGlass-v1, GolemEbony-v1, GolemMud-v1 in the same folder)
- Icons: none
- New Stuff: `#Golems`, `#BogOgre`

#### 2026-11-08 — The Heaven's Fury Longsword

The Heaven's Fury Longsword was the Thornblade. It now has its own model: a polished silver blade
with a ruby in place of the green gem. The first build did not light the ruby, and the gem on the
Heaven's Fury shield did not glow either; both were fixed and confirmed in game on 2026-11-08. The
inventory icon, the Thornblade icon with a ruby, was confirmed on 2026-11-09.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-HeavensFury-Longsword-v4-sunlight-profile-near.png`
- Icons: `HeavensFuryLongsword_WeapHeavensFuryLongsword.png`
- New Stuff: `#HeavensFuryLongsword`

#### 2026-11-09 — Path of Iron: the altar swords and the grave slab

In the Path of Iron quest, the two Heaven's Fury swords used the form of a loose weapon, so they fell
over wherever the game's physics dropped them. They now use a fixed form, made from a vanilla sword
stand, and stand upright with a third of each blade in the altar. The grave slab of Vena, Melus
Petilius's wife, is now weathered stone like her gravestone; the first stone tried had a gabled lid
and was replaced with a flat one. Both were confirmed in game on 2026-11-09.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-quest-PathofIron-MelusGrave-v2-pray.png`
- Icons: none
- New Stuff: `#path-of-iron`

#### 2026-11-14 — Shadowscale armor  (id `a-b1-shadowscale`)

In alpha93 the Ancient Harbinger armor used the Deluxe Edition Cataclysm models with the Deluxe
patch, and the Obsidian armor without it. In both installs it is now a darkened set of its own:
near-black plate and leather with iron trim, and blood-red details. The
first build in game read grey in sunlight and brown in the red; the dark plate then looked like
plastic, until every piece was given one shared set of black and trim materials. The helmet was
fitted to Khajiit heads. The armor was approved in game on 2026-11-14.

- Images: none
- Icons: `Shadowscale_Cuirass.png`, `Shadowscale_Helmet.png`, `Shadowscale_Shield.png` (Deluxe variants: `*_DE.png`)
- New Stuff: `#Shadowscale`

#### 2026-11-15 — Campfires, Strid River and West Kvatch  (id `a-b1-camps`)

An OOO campfire showed only logs in the remaster. A vanilla campfire with flames, smoke and light
was added at Smoke Hole, Strid River, West Kvatch, Ice Dragon Clan Camp and Arctic Wolves' Clan Camp,
and the fires at Smoke Hole, Ice Dragon Clan and Arctic Wolves' Clan were confirmed in game on
2026-11-15. The Strid River fire also burns in game. OOO dug a flat pad into the ground at Strid River, and the Remastered ground sits up to
58 units above it, with a border wall across the camp; the camp was moved clear of the wall onto the
Remastered ground, and the grass under its bedrolls removed. The same day, Strid River and the West
Kvatch camp, moved again on 2026-11-12, were confirmed in game, with the rangers asleep
flat on their bedrolls.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-places-OOO-StridRiverCamp-night.png` (the fire at night; already on New Stuff as `images/quests/OBR-places-OOO-StridRiverCamp-night.jpg`. The file on disk is spelled `StridRiverCamp`, not `StridRuverCamp`)
- Icons: none
- New Stuff: `#camps`

#### 2026-11-17 — Ancient Harbinger becomes Shadowscale

The set was renamed Shadowscale, with the same items, on 2026-11-16, and the new names were confirmed
in game. The Shadowscales are the Argonian members of the Dark Brotherhood, and the new name ties the
set to them for the hidden search that Ocheeva's letter starts (2026-11-22). The weapons' glow color,
a dark blood red, was confirmed the same day. On 2026-11-17 the grips, the bowstring and the
scabbards were confirmed free of stray glow.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-Shortsword-v74-sunlight-profile-sheathed-near.png`
- Icons: `Shadowscale_Longsword.png`, `Shadowscale_Shortsword.png`
- New Stuff: `#Shadowscale`

#### 2026-11-19 — RAX: NPCs no longer lose their cuirass

An NPC asleep in a one-piece outfit and woken by combat, for example OOO's Bosmer rangers, put on
greaves, gauntlets and boots but no cuirass, and fought bare-chested until their sleep package ended,
although their inventory showed the cuirass equipped. The game started loading the cuirass, then
cancelled the load when it took the outfit off; RAX now sends the cancelled equip again. The fix was
confirmed in game on 2026-11-18 and turned on by default on 2026-11-19. The same day the RAX debug
settings moved to the options folder, so the default install has every fix on and every debug log
off, and two new debug logs were added for testers: one for what nearby NPCs equip and wear, one for
the game's map-streaming list.

- Images: none
- Icons: none
- New Stuff: none (the changelog and the README cover RAX)

#### 2026-11-22 — The Imperial Notice header

The remaster had given OOO's posted notices the Black Horse Courier front page. These notices are
posted by the local count or countess, and in classic OOO they carried an Imperial Notice header with
the Imperial dragon seal. The Remastered paper and text columns were kept and the masthead replaced
with the Imperial dragon and "Imperial Notice" lettering. The new header was confirmed in game on
2026-11-22.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-Bravil-lamp-near.png` (before: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-Cheydinhal-gate-close.png` shows the old Black Horse Courier masthead)
- Icons: none
- New Stuff: `#notices`

#### 2026-11-22 — Ocheeva's letter

An "Old Letter to Teinaava and Scar-Tail" now lies on the table in Ocheeva's quarters in the
Cheydinhal Sanctuary. With the Shadowscale name, it starts a hidden quest with no journal entry: to
find the Shadowscale armor and weapons in the game. Each Shadowscale, an Argonian member of the
Dark Brotherhood, carries a Shadowscale Dagger, and the rest of the set must be found as random loot
in rare containers. The letter was confirmed in game on 2026-11-22.

- Images: none
- Icons: `Shadowscale_Dagger.png`
- New Stuff: `#Shadowscale`

#### 2026-11-24 — The wall notices  (id `a-b1-notices`)

OOO's posted notices fell to the ground, because OOO bound them to the form of a loose item, and the
form decides the physics. They now use a fixed notice form: they stay on the wall, open in the
reader, and cannot be taken. Each notice was then fitted to its Remastered wall, post, pillar or
tree. By 2026-11-24 all 35 notices were verified in game.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-Skingrad-HollowayTree-near.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-WhiteStallion-near.png`
- Icons: none
- New Stuff: `#notices`

#### 2026-11-27 — Shadowscale weapons completed

The nine weapons' glow turned orange in sunlight; lowering its level fixed it on 2026-11-19. The
warhammer's model had open gaps that showed the sky through the head; it was rebuilt with the gaps
closed and accepted in game on 2026-11-24, and the weapons' black was lightened one step on
2026-11-25. The gems on the swords then looked uneven and lost detail, because the game drew the
low-detail backup model at a short distance; every Shadowscale weapon now carries a full-detail
backup. The weapons were confirmed in game on 2026-11-27.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-Claymore-v74-sunlight-profile-near.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-WarHammer-v74-sunlight-profile-close.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-Dagger-v75-sunlight-profile-sheathed-near.png`
- Icons: `Shadowscale_Claymore.png`, `Shadowscale_Warhammer.png`, `Shadowscale_BattleAxe.png`, `Shadowscale_Dagger.png`, `Shadowscale_Bow.png`
- New Stuff: `#Shadowscale`

#### 2026-11-28 — Goblin Tribal Shields

The seven OOO goblin shields used the vanilla leather shield. Each is now painted for its tribe:
Bloody Hand, Rock Biter, Skull Breaker, White Skin, Three Feather, Sharp Tooth and Dust Eater, with
blue-iron studs and bosses and a full-detail model. All seven were approved in game on 2026-11-28.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-GoblinTribal-Shield-G2-RockBiter-v22-profile-sunlight.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-GoblinTribal-Shields-v22-GND.png`
- Icons: `GoblinTribalShields_GoblinShield1BloodyHand.png` through `GoblinTribalShields_GoblinShield7DustEater.png` (7 files)
- New Stuff: `#GoblinTribalShields`

#### 2026-11-29 — Full detail up close  (id `a-b1-detail`)

The Heaven's Fury Longsword's ruby did not take light like the rest of the set, and the sword looked
low-detail in first person. Its backup model held 7,136 of the blade's 75,186 triangles. The ruby now
uses the same gem material as the Heaven's Fury Claymore and shield, and the backup is a full-detail
copy; both were confirmed in game on 2026-11-29. The same day, the Ayleid, Ancient Mithril and Obsidian
weapons were given full-detail backups and confirmed in game, followed by the four stages of Light of
Dawn.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-HeavensFury-Longsword-v4-sunlight-profile-near2.png` (no screenshot of the full-detail builds was found; the latest Light of Dawn shot is `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-item-OOO-LightOfDawn-FullyRestored-23-sheathed.png`)
- Icons: `HeavensFuryLongsword_WeapHeavensFuryLongsword.png`, `Obsidian_Longsword.png`
- New Stuff: `#HeavensFuryLongsword`, `#Ayleid`, `#Obsidian`, `#LightOfDawn`

#### 2026-11-29 — Path of Iron: Vena's grave

A dead bush grew out of the middle of Vena's grave slab, and grass grew through it. The bush was
removed, and the grass is cleared along the outline of the slab. This was confirmed in game on
2026-11-29.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-quest-PathofIron-MelusGrave-v2-night.png`
- Icons: none
- New Stuff: `#path-of-iron`

#### 2026-12-01 — Light of Dawn and the Ayleid pommel stones

The fully tainted Light of Dawn looked shiny in sunlight where it should look tarnished and dull, and
the restored stages leaned orange. Every stage now uses a metal material with a tarnish that fades as
the sword is restored; when this made the restored blade look almost black, the blade was kept as
dark as the tainted stages so the flame etching keeps its contrast. The Ayleid pommel stones did not keep
one consistent shape and bled into the metal around them, and the longsword's etching bled into the
plain blade; the pommel stones now follow one shape and the etching keeps clean lines. Both were approved in
game on 2026-12-01.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-item-OOO-LightOfDawn-FullyTainted-23-dropped.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-item-OOO-LightOfDawn-FullyRestored-23-sheathed.png` (no screenshot of the 2026-12-01 builds was found; the latest Ayleid shots are `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-item-OOO-AyleidWeapons-v39-BattleAxe-interior-light-near.png` and the v38 Claymore)
- Icons: `Ayleid_LongSword.png`, `Ayleid_Claymore.png` (already on the site under `images/item-tracker-assets/`)
- New Stuff: `#LightOfDawn`, `#Ayleid`

#### 2026-12-02 — The back of the Ancestral shield

On the back of the Ancestral shield the straps and the filigree trim were painted blue. The straps
and the trim now keep their own color, and the band strokes of the vanilla shield are laid over in
the trim tone. This was approved in game on 2026-12-02.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-Ancestral-Armor_M-v13-profile-shield.png` (latest shield shot found; it predates this fix)
- Icons: `Ancestral_Shield.png`
- New Stuff: `#Ancestral`

#### 2026-12-03 — Arctic Wolves' Clan Camp

Snow and grass grew through the tents and bedrolls at Arctic Wolves' Clan Camp, and rocks stood in a
bedroll. The snow under the camp now melts to the frozen dirt beneath it, with a gradual edge, the
grass is cleared, and the rocks are gone. The earlier edits had landed about 4,000 units from the
camp, because they used coordinates from an old copy of the OOO plugin. The camp was confirmed in
game on 2026-12-03. At Ice Dragon Clan Camp two tents were pitched on steep ground; they were moved
to flatter ground, confirmed in game on 2026-12-06 (see that date).

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-places-OOO-ArcticWolvesCamp-day.png`
- Icons: none
- New Stuff: `#camps`

#### 2026-12-04 — Smoke Hole ground and the Ancestral gauntlets

At Smoke Hole the ground under the tents, bedrolls and fires is now soil without grass, confirmed in
game on 2026-12-04. The same day the Ancestral gauntlets were approved in game: blue had leaked into
their silver trim, with white specks and broken trim between the finger plates, and the trim now
follows the hand-made silver masks of the set.

- Images: set shot: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-Ancestral-Armor_M-v14-sunlight.png`
- Icons: `Ancestral_Gauntlets.png`
- New Stuff: `#camps`, `#Ancestral`

#### 2026-12-05 — Armor on the ground

Armor dropped on the ground showed the vanilla armor it was cloned from, for example vanilla Amelion
for Ancestral, because each armor form still named the vanilla ground model. On 2026-12-04 the forms
of all 35 armor sets, the 3 Ancestral sets among them, were pointed at their own ground, shield and
helmet models. On 2026-12-05 Shadowscale got its own five ground models, and the Gray Fox bracer was
pointed at its own. They were confirmed in game on 2026-12-05.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-Longsword-v74-sunlight-GND.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-WornDwemer_M-v1-GND-shadows-near.png`
- Icons: none
- New Stuff: none (no card covers this; the changelog would)

#### 2026-12-05 — Elven Night, Sky and Eldar

The Elven Night armor showed low-resolution specks of grime on its metal, and its helmet clipped
through a Khajiit's face. Metal is now the default surface on the Elven Night, Sky and Eldar armor, so
the specks are gone, and the helmets were given the game's helmet fit for Khajiit, then narrowed in
steps until only a small clip at the cheek remained. This was confirmed in game on 2026-12-05.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-ElvenNight-Armor_M-v6_profile-sunlight.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-ElvenSky-Armor_F-v6_profile-sunlight.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-ElvenEldar-Armor_F-v6_profile-sunlight.png`
- Icons: `ElvenNight_Helmet.png`, `ElvenSky_Helmet.png`, `ElvenEldar_Helmet.png`
- New Stuff: `#ElvenNight`, `#ElvenSky`, `#ElvenEldar`

#### 2026-12-06 — NPCs walk around OOO objects  (id `a-b1-travel`)

NPCs find their way on the game's navigation data, and that data does not include the objects OOO
adds to Tamriel, so NPCs walked into OOO tents, clutter and dungeon entrances and stopped. The data
under the Arctic Wolves' Clan Camp was rebuilt with the OOO objects cut out. On 2026-12-06 the clan
members walked through the camp instead of around it, and every one of them found a bed and slept.
The same rebuild was then made under OOO's camps, dungeon entrances and clutter across Tamriel.

- Images: none found (`X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\` holds only two camp shots, `OBR-places-OOO-ArcticWolvesCamp-day.png` and `OBR-places-OOO-StridRiverCamp-night.png`, both used above)
- Icons: none
- New Stuff: none (the changelog covers NPC travel)

#### 2026-12-06 — Ice Dragon Clan Camp

At Ice Dragon Clan Camp two tents with their bedrolls were pitched on ground that slopes 20 to 27
degrees. They were moved to flatter ground in an open space on the west side of the camp, and the
snow was melted under the tents and the fire. The clutter of the two tents stayed at the old spots
at first; it was moved with its tent and then off the tent poles. Bottles and jugs that went missing
after the move, and a bowl at the fire, show again. One clan member appeared half buried beside a
stool at the fire and another inside a tent, because the game picks an NPC's appear point at random
around its spawn point; four spawn points were moved to clear ground. The camp was confirmed in game
on 2026-12-06.

- Images: none found (no Ice Dragon shot in `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\`)
- Icons: none
- New Stuff: `#camps`

#### 2026-12-11 — Snow Mountain Lions and Shadow Wolves  (id `a-b1-creatures2`)

OOO's Snow Mountain Lions, Jephre's Arctic Claws among them, used the vanilla mountain lion. They now
have a plain near-white coat with a grey tail tip. OOO's Shadow Wolves, the Giant Shadow Wolf and Long
Fang among them, used the dog model. They are now real wolves, cloned from the vanilla wolf, with a
dark grey coat, the darker stripes of classic OOO's Shadow Wolf and reddish paws. Both were accepted
in game on 2026-12-11.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-SnowMountainLion-v1-stalking.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-ShadowWolf-v1-stalk.png`
- Icons: none
- New Stuff: `#SnowMountainLion`, `#ShadowWolf`

#### 2026-12-11 — The Shivering Isles wisps

OOO's 21 Shivering Isles wisps, in eight families, all looked like the vanilla amber Will-o-the-Wisp
in the remaster; in classic OOO each family had its own look. Each family now has its classic
colors: Will-o-the-Wisp, Baleful Spirit, Blood Cloud, Eidolon, Higgs, Small God, Vatte-lys and
Vafurlogi, with the Baleful Spirit and the Blood Cloud as dark clouds. The colors were accepted in
game on 2026-12-11, but every family still died with the vanilla wisp's death burst and left the
vanilla wisp's corpse. Each family now has its own death burst and corpse in its own colors,
approved in game the same day.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-SmallGod-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-BalefulSpirit-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-BloodCloud-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-Eidolon-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-Higgs-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-Vafurlogi-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-VatteLys-v1-night.png`, `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-SI-OOO-creature-Wisp-v1-variant1.png` (no file name marks a shot of the death burst or corpse; the folder also holds `Wisp-v1-variant2` and ten `VatteLys` combat shots, two v1 and eight v2, not opened)
- Icons: none
- New Stuff: `#Wisps`

#### 2026-12-11 — Jaguars

OOO's Jaguars, with Ol' Lurker, Jephre's Shadow and Jephre's Jungle Guardian, used the mountain lion.
They now have an orange coat with dark rosettes on the mountain lion body. In the first in-game look
the white of the belly reached too far up the sides, and the pattern changed abruptly from the small
spots of the head to the large rosettes of the neck. The white now stays under the belly, and the
rosettes get smaller toward the head, with small spots on the neck. The tail then had a plain ring
before its black tip; the tail spots now run into the tip. The Jaguars were approved in game on
2026-12-11.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Jaguar-v3-side-charge.png` (before: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-Jaguar-v1-side.png` shows the first coat, with the belly white too high)
- Icons: none
- New Stuff: `#Jaguar`

#### 2026-12-12 — Smoke Hole: out of the camp and on to the gate

The Smoke Hole camp lies across the border of two sections of the navigation data, and the first
rebuild left no path across that border: the rangers circled the camp and got stuck at a tent. With
the paths across the border restored, the rangers moved between the stools and the campfire on
2026-12-07, but climbed over a tent at the camp's edge. That tent was then cut out of every section
it reaches, and on 2026-12-08 no one walked on a tent. On their daily trip to an Oblivion gate the
rangers went west toward Anvil and ran in circles there. No road runs near the camp, so the game sent
them along the road by Anvil, and an NPC circles at a road point far above or below the Remastered
ground, because the game gives it the next point only when it is within 100 units of the
current one. 38 new road points, set on the Remastered ground, now lead the rangers from near their
camp to the gate, and a bed exit inside a tent, which the tent's cut-out covered, is clear. On
2026-12-12 no ranger got stuck in the camp, and all three rangers followed the new road points to
the gate. The road is in the OOO plugin, based on the road of the Unofficial Oblivion Remastered
Patch, so players with and without that patch get it.

- Images: none found (no Smoke Hole shot in `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\`)
- Icons: none
- New Stuff: none (the changelog covers NPC travel)

#### 2026-12-12 — Frost Titans

OOO's eight Frost Titans looked like a plain minotaur. They now use the Minotaur Lord body in
white-grey. In the first in-game look the horns were still the Minotaur Lord's black ones, the fur
did not turn white, and the skin looked a little pink at dusk and dawn. The horns are now pale, the
fur is white, and the pink is gone from the skin. The Frost Titans were approved in game on
2026-12-12.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-FrostTitan-v2-side-rush.png`
- Icons: none
- New Stuff: `#FrostTitan`

#### 2026-12-12 — Dead Citizens of Passwall

The Remastered OOO plugin had none of classic OOO's six placements of the Dead Citizens of Passwall,
so none appeared in the game. The six placements and the citizens' name are back in the OOO plugin.
All ten citizens, human, Argonian and Orc, now use three grey zombie variants made from the vanilla
zombies, one of them one-armed, with the skin color of classic OOO's citizens. They were verified in
game on 2026-12-12.

- Images: `X:\dev\OblivionRemastered_SpawnClone\original\UE5_OOO_CreatureReference\OBR-OOO-creature-DeadCitizen-v1-tongue1.png` (other variants in the same folder: `DeadCitizen-v1-onearm`, `DeadCitizen-v1-notongue`)
- Icons: none
- New Stuff: `#Passwall`

#### 2026-12-12 — Valen and Heavy Valen

The Valen and Heavy Valen armor of OOO's Sylvan rangers, 12 pieces, now shares one look: OOO's Elven Night armor with green-black cloth and slightly green metal,
with their own inventory icons. The set was verified in game on 2026-12-12.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-Valen-Armor_M-v1-front-sunlight.png` (other views in the same folder: `Valen-Armor_M-v1-profile-sunlight-attack`, `Valen-Armor_M-v1-profile-sunlight-charge`)
- Icons: `Valen_Cuirass.png`, `Valen_Helmet.png`, `Valen_Shield.png`, `Valen_Gauntlets.png`, `Valen_Greaves.png`, `Valen_Boots.png` (one icon set serves both; no Heavy Valen files in the folder)
- New Stuff: `#Valen`

#### 2026-12-13 — Seran Camp

OOO turns Seran Camp into a camp of slave traders with a pen for their Argonian prisoners. Grass and plants grew
through its OOO tents and bedrolls, a rock floated above the ground, and the slave guards' bedroll, sack and stool
stood against the cliff on the steep hillside beside the pen, where the guards walked into the cliff face. The ground
under the tents and bedrolls is now soil without grass, the plants inside a tent are gone, the rock sits on the
ground, and the guards' bedroll, sack and stool moved to the other side of the pen. The navigation data near the pen
was rebuilt, so NPCs no longer walk into the cliff. All of this was tested in game on 2026-12-13.

- Sources: MapClone `docs/camps-ground-paint-tracker.md` (Seran build, SERAN-T1 to SERAN-T4), `investigations/seran-cliff-probe/README.md` (SERAN-CLIFF-T3-v4, "Cliff is fixed")
- Images: `X:\dev\OblivionRemastered_MapClone\original\OOO_UE5_Places\OBR-place-OOO-SeranCamp-expanded-slavers.png` (already on New Stuff as `images/quests/OBR-place-OOO-SeranCamp-expanded-slavers.jpg`)
- Icons: none
- New Stuff: `#SeranCamp`, `#slavers-quest`

#### 2026-12-16 — Nayon Camp and Marsh-Punk Camp  (id `dl-2026-12-16-nayon`)

Three OOO tents, a table and two rocks at Nayon Camp never showed in the Remaster, because their records had
no ID that links them to a Remastered model. The records now have one, and the tents and the table appear.
Tall grass and bushes grew through the bedrolls at Nayon Camp and through OOO's two tents at Marsh-Punk Camp.
The ground under them is now soil without grass. Marsh-Punk was confirmed in game on 2026-12-15 and Nayon on
2026-12-16.

- Sources: NAYON-T1, NAYON-T2, MARSHPUNK-T1
- Images: `images/places/OBR-place-OOO-MarshPunkCamp-expanded-slavers2.jpg`
- New Stuff: `#NayonCamp`, `#MarshPunkCamp`

#### 2026-12-16 — Two more Skyrim bandit camps, and Hidden Camp  (id `dl-2026-12-16-bandits`)

OOO flattened the ground under two small camps of Skyrim Bandits, one near Cloud Ruler Temple and one east of
Hidden Camp. The Remastered ground kept its slope, so tents and stools floated by up to 1.9 m. The ground at
both camps now has OOO's flat shape, and the rocks on it were laid on the new ground or removed. The fire east
of Hidden Camp burned the player with no flames to see; a campfire now burns there. At Hidden Camp, two of the
base game's tents had stakes in solid rock, and each moved about half a metre. All of this was confirmed in
game on 2026-12-16.

- Sources: ARCTIC1-T3-v4, ARCTIC3-T3-v4, ARCTIC3-T3-v5, HIDDEN-T1 RETEST1
- Images: none supplied
- New Stuff: `#SkyrimBanditCamps`

#### 2026-12-17 — Snow on the tents  (id `dl-2026-12-17-snow`)

The 16 tents at the four Skyrim bandit camps were plain cloth in the snow. They now use the game's snow-
covered tents, and the snow on the ground comes up to them. This was confirmed in game at the two clan camps
on 2026-12-17.

- Sources: SNOWTENT-R2-T1, PAIRFIX-T2-v2
- Images: none supplied
- New Stuff: `#camps`

#### 2026-12-18 — Dinner at Ice Dragon Clan Camp  (id `dl-2026-12-18-icedragon`)

The fire at Ice Dragon Clan Camp stood in a steep gully, and three of its five stools were sunk in the slope.
The floor of the gully is raised and level, and the stools stand around the fire. On 2026-12-18 the whole clan
sat down there for dinner and later slept in its tents. A jewelry box and a nugget that hung about 22 m
up in the air are now in Marlek's tent.

- Sources: MARLEK-R2-T2, MARLEK-R3-T1
- Images: none supplied
- New Stuff: `#IceDragonCamp`

#### 2026-12-19 — Snow at Arctic Wolves' Clan Camp  (id `dl-2026-12-19-arcticwolves`)

The roof over Vyka's alchemy table was plain cloth. It is now one roof covered in snow. The snow on the ground
reaches the walls of the tents and thins out toward the fire. This was confirmed in game on 2026-12-19.

- Sources: SNOWROOF-T2, VYKASNOW-T3
- Images: `images/places/OBR-place-OOO-ArcticWolvesClanCamp-final2.jpg`, `images/places/OBR-place-OOO-ArcticWolvesClanCamp-final1.jpg`, `images/places/OBR-place-OOO-ArcticWolvesClanCamp-VykaAlchemyTable.jpg`
- New Stuff: `#ArcticWolvesCamp`

#### 2026-12-20 — NPCs open the doors in OOO's dungeons  (id `a-b1-dungeons`)

OOO's dungeon maps are copies of base-game maps, and their objects still carried the base game's IDs. No OOO
door matched one, so the game made a second door that the player could use and NPCs could not. This is a bug in how the base game handles interior doors that a mod adds. Lights, bridges
and walls had the same fault, and many of them stood twice in the same place. About 8,300 objects in the 17
dungeons now carry the ID of the OOO object they belong to. In Cehani, NPCs used both inner gates in game on
2026-12-20: a Bosmer ranger opened the gate in his way and attacked the Sylvan Warsmer behind it. The doors of
Arondar and Barastas were checked the same day, and those of the smugglers' caves by 2026-12-22.

- Sources: MapClone docs/test-locations.md: CEHGATE-T1-v5, PAIRGEN-T1, PAIRGEN-T2
- Images: `images/places/OBR-place-OOO-Cehani-BosmerRaid.jpg`
- New Stuff: `#ruins`, `#caves`

#### 2026-12-20 — The entrance and the treasury of Cehani  (id `dl-2026-12-20-cehani`)

The paving in front of Cehani stood 60 to 113 cm over the slope, and an NPC can step up 44 cm, so Bosmer
rangers from the Smoke Hole camp stood stuck at its edge. The ground on the downhill side is raised to meet
the paving, and the navigation data there is rebuilt. The rangers now walk straight in and attack. Inside, the
treasury chest cut into a curved wall and did not touch its shelf; it now sits on the shelf. Both were
confirmed in game on 2026-12-20.

- Sources: CEHLEDGE-T1, CEHCHEST-T1-v2
- Images: none supplied
- New Stuff: `#Cehani`

#### 2026-12-20 — Sylvan enemies start inside the ruins  (id `dl-2026-12-20-sylvan`)

When six parts of Arondar, Barastas and Narind were built for the Remaster, the points where the game starts
enemies stayed about 85 m above them. Many Sylvan enemies started on top of the ruins, outside the walls, and
some fell through the world. The 3,209 points now lie on the floors. This was confirmed in game in Arondar and
Barastas on 2026-12-20.

- Sources: SPAWNPGRD-T1 (Narind fixed in the data, not walked)
- Images: `images/places/OBR-place-OOO-Arondar-SylvanWarsmer.jpg`, `images/places/OBR-place-OOO-Arondar-SylvanLeader2.jpg`
- New Stuff: `#Arondar`, `#Barastas`

#### 2026-12-21 — A day in the camps  (id `dl-2026-12-21-campnpcs`)

The navigation data around OOO's camps and entrances was rebuilt once more, from the shape of the ground, the
rocks and the OOO objects. On 2026-12-21 Vyka's clan patrolled its camp, Vyka sat down at her table, and all
of them went to bed in their tents. The Ice Dragon clan patrolled, ate, slept and woke. The camps at West
Kvatch and Strid River and the bandit camp near Cloud Ruler Temple were confirmed the same day.

- Sources: NAVREBAKE-T1
- Images: `images/places/OBR-place-OOO-StridRiverCamp-Bosmer.jpg`, `images/places/OBR-place-OOO-WestKvatchCamp-Bosmer.jpg`
- New Stuff: `#camps`

#### 2026-12-21 — The way out of Rosulas  (id `dl-2026-12-21-rosulas`)

The exit of Rosulas placed the player above the roof of the entrance, because the exit point was behind the
door, under the hillside. The exit point is now in front of the door, and the ground under the entrance is
raised to support the walkway. The player now stands on the walkway after leaving. This was confirmed in game
on 2026-12-21.

- Sources: RSEXIT-T4-v2
- Images: `images/places/OBR-place-OOO-Rosulas.jpg`
- New Stuff: `#Rosulas`

#### 2026-12-21 — Drowned Hopes and Deep Cover  (id `dl-2026-12-21-caves`)

Two base-game traps were left over in Drowned Hopes Cave, and their planks stopped the Argonians who swam
past. Both traps are removed. In Deep Cover Cave, mud ran over one bedroll and another stood in the rock; both
moved, and three mushrooms that floated or were buried stand on the cave floor. Drowned Hopes was confirmed in
game on 2026-12-21 and Deep Cover on 2026-12-22.

- Sources: DHCTRAP-T1-v1, PAIRGEN-T2, open-test-asks 4
- Images: none supplied
- New Stuff: `#caves`

#### 2026-12-22 — RAX: a shirt over a cuirass  (id `dl-2026-12-22-slotfix`)

An NPC could show a shirt while its inventory showed a cuirass equipped, because the game drew an older item
than the one it had put on last. Like the missing cuirass fixed on 2026-11-18, this is a bug in the base game.
RAX now sends the newest equip request again. The fix covers one body slot at a time. An outfit that covers
several, such as a robe, could still replace a cuirass, so three such outfits were taken off the Sylvan
enemies' clothing list. The fix was confirmed in game on 2026-12-22 and is on by default.

- Sources: RAX slot fix; VALENGEAR list change (its own logged test has no recorded result)
- Images: none supplied
- New Stuff: none

#### 2026-12-22 — Gloom Way, Blood Clot and Red Gill  (id `dl-2026-12-22-gloomway`)

In Whispering Echoes Grotto, the lower part of Gloom Way Cave, one campfire burned the player with no flames
to see, and its logs were inside the rock. A visible campfire now burns in the rock bowl. The fire pit burned
as a full bonfire that did no damage, where classic OOO has small flames; it is now a glowing woodpile with
one low flame that burns. Two bedrolls, one of them Yeshani's, stand on wooden platforms, and the barrels and
crates rest on the rock. A pile of hay on the bench is gone, so the Argonians sit down to eat. In Red Gill
Cave the campfire burned the player only from the east; now it burns from the west too. In the last chamber of Blood Clot Cave two bonfires burned far too tall; both are now low fires like the one in Gloom Way. All of this was
confirmed in game on 2026-12-22.

- Sources: GWCFIRE-T1-v1, GWCCLUT-T1-v1, GWCBED-T1-v1, GWCGBF-T4-v1, open-test-asks 1, 2, 5
- Images: `images/npcs/OBR-OOO-npc-Yeshani-GloomWayCave-WhisperingEchoes-ArgonianSmugglers.jpg`, `images/places/OBR-place-OOO-GloomWayCave-WhisperingEchoes-ArgonianSmugglers-Yeshani2.jpg`, `images/places/OBR-place-OOO-BloodClotCave.jpg`
- New Stuff: `#GloomWay`

#### 2026-12-22 — NPCs walk around the furniture in the dungeons  (id `dl-2026-12-22-dungeonnav`)

The navigation data in OOO's dungeons came from the base-game maps they were copied from, so it did not
include the benches, stools, crates, barrels and fires that OOO adds. NPCs got stuck on them, most of all in
the last chamber of Blood Clot Cave and in Whispering Echoes Grotto. Most of the dungeons have two or three parts, 34 in all. The data was rebuilt in the eleven parts where such objects stood in the way; the other 23 needed no change. On 2026-12-22 the Argonians of
Blood Clot Cave chased the player through the whole of Blood Wound Deep and back, and none got stuck. The other ten parts were confirmed the same day.

- Sources: MapClone investigations/interior-navmesh, docs/test-locations.md: INAV-T1-v1, INAV-T2-v1, INAV-T3-v1, INAV-T4-v1
- Images: `images/places/OBR-place-OOO-BloodClotCave-Smugglers.jpg`
- New Stuff: `#caves`

#### [TODO: release date] — beta1 released

[TODO: one line on the last test before the release, as in alpha93.]

---

## Open questions for the user

- Release date: still `[TODO]` (intro and last milestone). The "what beta means" line is left out (user, 2026-12-05).
- Road fix: the release notes name 54 road points of the UORP road moved onto the Remastered ground. No
  game run has used them yet (MapClone `docs\handoff-digest.md`, 2026-12-13: "No run used the 54 Z fixes
  so far"), so the 2026-12-12 milestone leaves them out. Add them now, or after a run?
  **Answered (user, 2026-12-13): "Leave them out".**
- Screenshots: none found for Ice Dragon Clan Camp or the Smoke Hole rangers. Do you have any?
  **Answered (user, 2026-12-13):** `OBR-place-OOO-IceDragonClanCamp-birdseye.png` and
  `OBR-place-OOO-SmokeHoleRangerCamp-morning.png` in MapClone `original\OOO_UE5_Places\`; both are on the page.

## Sources read

- **Release scope:** `X:\dev\OblivionRemastered_OOO\docs\release-highlights\beta1.md`.
- **Format and voice:** `X:\dev\devnull\docs\OOO\OBR\devlog.html` lines 80-180 (alpha93 section); anchor
  list of `docs\OOO\OBR\new-stuff.html`.
- **ItemClone handoffs** (`X:\dev\OblivionRemastered_ItemClone\docs\`): first
  `handoff-2026-11-01-durableiron-s1-worniron-durableiron.md`, last
  `handoff-2026-12-03-ancestral-s2-gauntlet-trim-specks.md` (19 files; status sections of the
  Shadowscale ones, the wall-notices and Goblin handoffs in more depth).
  Also `docs\backlog.md` (beta1 list, Elven, Ancestral, ground models, Light of Dawn/Ayleid),
  `docs\wall-notices-method.md`.
- **ItemClone git log** since 2026-10-31: 539 commits, first 2026-11-01 (Light of Dawn form close-out),
  last 2026-12-05 (Elven merge).
- **SpawnClone handoffs** (`X:\dev\OblivionRemastered_SpawnClone\docs\`): first
  `handoff-2026-10-31-snowleopard-s1-tasks1-7.md`, last `handoff-2026-11-07-golems-s3-blood-water-round8.md`
  (15 files, seducer-* skipped). `work\pub\creature-tracker.json` (generated 2026-12-05T10:48:08),
  `docs\recon\golem-bogogre-records.md` (names). SpawnClone git log since 2026-10-31 (1,105 commits;
  creature commits from 2026-10-31 to 2026-11-08 read, seducer commits skipped).
  `docs\creatures.toml` was not read directly; its rulings and dates came through the tracker JSON.
- **Camps:** MapClone `docs\phase9-camps-handoff-2026-11-08.md` (status table to 2026-11-15),
  `docs\phase9-exterior-camps.md`, `docs\camps-ground-paint-tracker.md` (2026-12-02 to 2026-12-05),
  `docs\ooo-notes.md` (Ocheeva's letter), MapClone git log since 2026-10-31
  (136 commits, first 2026-11-08 camps audit, last 2026-12-05 Ice Dragon relocation plot). OOO git log
  since 2026-10-31 (19 commits; no camp or creature-name commits).
- **Screenshots and icons:** directory listings of ItemClone `original\UE5_OOO_ArmorReference\`,
  `original\UE5_OOO_WeaponReferences\`, `original\UE5_OOO_ItemsReference\`, SpawnClone
  `original\UE5_OOO_CreatureReference\`, and `docs\item-tracker-assets\`. No image was opened.
- **Gaps:** no ItemClone handoff exists for Heaven's Fury armor, the Heaven's Fury Longsword, the Path
  of Iron objects, Worn Dwemer, Goblin shields before approval, the full-detail sweep, the ground
  models or the Elven fix; those milestones rest on commit messages and `backlog.md`. No SpawnClone
  handoff covers the final Snow Leopard, Tundra Wolf and Arctic Bear rounds or the Bog Ogres; those
  rest on commit messages and the tracker JSON.
- **RAX:** the RAX section of the release highlights; `X:\dev\RAX` git log (torso fix verified in game
  2026-11-18, on by default 2026-11-19); OOO commits of 2026-11-19 (debug settings to the options folder).
- **User rulings of 2026-12-05** (relayed): Shadowscale with or without Deluxe, 35 ground-model sets,
  35 notices verified, Strid River fire works, Path of Iron scope, reason for the Shadowscale rename.

Added 2026-12-13 for the work after 2026-12-05:

- **SpawnClone creatures:** `git show main:docs/creatures.toml` (entries leopard, snowmountainlion,
  warg, wisps, frosttitan, passwallhuman: ruling, ruling_date, status, records, base); the change
  registers on main, `docs\change-register-{leopard,snowmountainlion,warg,wisps,frosttitan,passwallhuman}.md`
  (each fault and fix with the in-game rulings); `investigations\recolor-clones\03-wisp-variants\README.md`
  (the wisps' look before). `git log main --since=2026-12-05`, 113 commits without the Seducer ones,
  first 2026-12-10 (recolour tracker), last 2026-12-13 (Creature Tracker merge). Every
  `docs\handoff-2026-12-1*.md` in SpawnClone is a Seducer handoff (first s62 of 2026-12-10, last s75 of
  2026-12-13); none was read. In-game names: lesson OB-38 in `X:\dev\knowledge\domains\obr-modding.md`.
- **ItemClone Valen:** `docs\handoff-2026-12-12-valen-s1-valen-v1-verified.md` (the only Valen handoff),
  the Valen entry of `docs\backlog.md`, directory listing of `docs\item-tracker-assets\`.
- **MapClone camps:** `docs\camps-ground-paint-tracker.md` (camp inventory, work items, Ice Dragon
  sections 2026-12-02 to 2026-12-06), `docs\handoff-2026-12-05-marlek-camp.md` (Marlek-v6, Marlek-v7
  and the open problems).
- **MapClone NPC travel:** `docs\exterior-navmesh-tracker.md` (status, SMOKEHOLE-T1, SMOKEHOLE-T2,
  SMHC-T8 to SMHC-T8-v3), `docs\phase9-exterior-navmesh.md` (problem, AWNAV-T4 result),
  `docs\ooo-npc-travel-findings.md`, `docs\handoff-digest.md` (2026-12-13); handoffs, first
  `docs\handoff-2026-12-07-ext-navmesh-connectivity.md`, last `docs\handoff-2026-12-11-smokehole-nav-4.md`
  (opening sections only); `investigations\smokehole-nav\test-schedule.md` (searched for the run
  results). MapClone git log 2026-12-05 to 2026-12-07 (times of the 2026-12-06 results). Lessons OB-32,
  OB-33, OB-34 and OB-36 in `X:\dev\knowledge\domains\obr-modding.md`.
- **Screenshots:** directory listings of SpawnClone `original\UE5_OOO_CreatureReference\` and ItemClone
  `original\UE5_OOO_ItemsReference\`. No image was opened.
- **Gaps:** the six creature milestones rest on the change registers, `creatures.toml` and commit
  messages; no recolour handoff exists in SpawnClone `docs\`. The names Jephre's Arctic Claws, Giant
  Shadow Wolf and Long Fang were checked by the orchestrating session in the staged release's
  MagicLoader `Oscuro's_Oblivion_Overhaul_CREA.json` (2026-12-13), with the Jaguar names.
