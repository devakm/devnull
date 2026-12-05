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

beta1 was released on [TODO: release date]. [TODO: one or two lines on what the move from alpha to
beta means for players, as noted in the release highlights.] It gives seven groups of OOO creatures
their own look in place of a borrowed vanilla creature: snow leopards, ice wolves, polar bears,
gargoyles, Hell Hounds, ten kinds of golem and Bog Ogres. It adds the Heaven's Fury armor, the Ancient
Mithril weapons, the Heaven's Fury Longsword, the Shadowscale armor and weapons (called Ancient
Harbinger in alpha93), the Worn Iron, Durable Iron and Worn Dwemer armor and the seven Goblin Tribal
Shields. Weapons keep their full detail up close, armor dropped on the ground shows its own set's
model, the Path of Iron quest objects and OOO's 35 wall notices stay where they belong, and the OOO
camps are fitted to the Remastered ground.

### Arc cards

1. **Creatures with their own look** — anchor `a-b1-creatures` (points at milestone 2026-11-04, the arctic coats)
   OOO creatures that borrowed a vanilla creature's model now have their own. In one week, from
   2026-11-01 to 2026-11-07, seven groups were made and accepted in game: three arctic coats,
   gargoyles with horns and a stone hide, Hell Hounds wrapped in fire, ten golems on two atronach
   bodies, and Bog Ogres.

2. **Heaven's Fury and the Path of Iron** — anchor `a-b1-heavensfury` (points at milestone 2026-11-06)
   The Heaven's Fury armor, the nine Ancient Mithril weapons in the same style and the Heaven's Fury
   Longsword were built from 2026-11-05 to 2026-11-08. The quest objects of the Path of Iron
   followed: the two swords stand in the altar, the six armor pieces stand on armor stands, and
   Vena's grave slab matches its gravestone.

3. **Shadowscale** — anchor `a-b1-shadowscale` (points at milestone 2026-11-14)
   The set called Ancient Harbinger in alpha93 became Shadowscale: black armor and weapons with
   blood-red glowing gems. The armor was completed in five days. The weapons took two weeks, most of
   it on the glow in sunlight, see-through gaps in the warhammer and gems that changed shape at a
   short distance.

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
   The Remastered ground does not follow the ground OOO shaped for its camps. The camps were fitted
   to the Remastered ground, the campfires burn, and the grass and snow under the tents are gone.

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

#### 2026-11-04 — Snow leopards, ice wolves and polar bears  (id `a-b1-creatures`)

OOO's snow leopards borrowed the mountain lion, its ice wolves the vanilla dog, and its polar bears
the brown bear. The snow leopard got a spotted white coat, first seen in game on 2026-11-01; the
ice wolves became real wolves, cloned from the vanilla wolf, with a white winter coat; the polar
bears got a cream coat, after work on dark patches that showed under the fur. All three were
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

In a Deluxe install the Ancient Harbinger armor used the Deluxe Edition Cataclysm models. It is now a
darkened set of its own: near-black plate and leather with iron trim, and blood-red details. The
first build in game read grey in sunlight and brown in the red; the dark plate then looked like
plastic, until every piece was given one shared set of black and trim materials. The helmet was
fitted to Khajiit heads. The armor was approved in game on 2026-11-14.

- Images: none found (no Shadowscale armor screenshot in `UE5_OOO_ArmorReference`)
- Icons: `Shadowscale_Cuirass.png`, `Shadowscale_Helmet.png`, `Shadowscale_Shield.png` (Deluxe variants: `*_DE.png`)
- New Stuff: `#Shadowscale`

#### 2026-11-15 — Campfires, Strid River and West Kvatch  (id `a-b1-camps`)

An OOO campfire showed only logs in the remaster. A vanilla campfire with flames, smoke and light
was added at Smoke Hole, Strid River, West Kvatch, Ice Dragon Clan Camp and Arctic Wolves' Clan Camp,
and the fires at Smoke Hole, Ice Dragon Clan and Arctic Wolves' Clan were confirmed in game on
2026-11-15. OOO dug a flat pad into the ground at Strid River, and the Remastered ground sits up to
58 units above it, with a border wall across the camp; the camp was moved clear of the wall onto the
Remastered ground, and the grass under its bedrolls removed. The same day, Strid River and the West
Kvatch camp, moved again on 2026-11-12, were confirmed in game, with the rangers asleep
flat on their bedrolls.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-places-OOO-StridRiverCamp-night.png` (already on New Stuff as `images/quests/OBR-places-OOO-StridRiverCamp-night.jpg`)
- Icons: none
- New Stuff: `#camps`

#### 2026-11-17 — Ancient Harbinger becomes Shadowscale

The set was renamed Shadowscale, with the same items, on 2026-11-16, and the new names were confirmed
in game. The weapons' glow color, a dark blood red, was confirmed the same day. On 2026-11-17 the
grips, the bowstring and the scabbards were confirmed free of stray glow.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-item-Shadowscale-Shortsword-v74-sunlight-profile-sheathed-near.png`
- Icons: `Shadowscale_Longsword.png`, `Shadowscale_Shortsword.png`
- New Stuff: `#Shadowscale`

#### 2026-11-24 — The wall notices  (id `a-b1-notices`)

OOO's posted notices fell to the ground, because OOO bound them to the form of a loose item, and the
form decides the physics. They now use a fixed notice form: they stay on the wall, open in the
reader, and cannot be taken. The remaster had given them the Black Horse Courier front page; in
classic OOO they carried an Imperial Notice header, so they now have an Imperial dragon and
"Imperial Notice" lettering, confirmed in game on 2026-11-22. Each notice was then fitted to its
Remastered wall, post, pillar or tree, and by 2026-11-24 the 32 notices a player can see were
confirmed in game; the 3 Anvil notices that appear only during a quest were closed without a visit.

- Images: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-Bravil-lamp-near.png`, `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ItemsReference\OBR-item-OOO-Notices-Skingrad-HollowayTree-near.png` (avoid `OBR-item-OOO-Notices-Cheydinhal-gate-close.png`: it shows the old Black Horse Courier masthead)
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

#### 2026-11-29 — Path of Iron: the armor stands and the grave

OOO places the six Heaven's Fury armor pieces in six dungeons, and like the swords they fell as loose
items. They now stand on armor stands made from the vanilla Knights of the Nine stands, confirmed in
game on 2026-11-29. The same day, a dead bush that grew out of the middle of Vena's grave slab was
removed, along with the grass around the slab, and this was confirmed in game.

- Images: none found for the armor stands; grave: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_WeaponReferences\OBR-OOO-quest-PathofIron-MelusGrave-v2-night.png`
- Icons: none
- New Stuff: `#path-of-iron`

#### 2026-12-03 — Arctic Wolves' Clan Camp

Snow and grass grew through the tents and bedrolls at Arctic Wolves' Clan Camp, and rocks stood in a
bedroll. The snow under the camp now melts to the frozen dirt beneath it, with a gradual edge, the
grass is cleared, and the rocks are gone. The earlier edits had landed about 4,000 units from the
camp, because they used coordinates from an old copy of the OOO plugin. The camp was confirmed in
game on 2026-12-03.

- Images: none found
- Icons: none
- New Stuff: `#camps`

#### 2026-12-04 — Smoke Hole ground and the Ancestral gauntlets

At Smoke Hole the ground under the tents, bedrolls and fires is now soil without grass, confirmed in
game on 2026-12-04. The same day the Ancestral gauntlets were approved in game: blue had leaked into
their silver trim, with white specks and broken trim between the finger plates, and the trim now
follows the hand-made silver masks of the set.

- Images: none found for Smoke Hole or the gauntlets; set shot: `X:\dev\OblivionRemastered_ItemClone\original\UE5_OOO_ArmorReference\OBR-OOO-item-Ancestral-Armor_M-v14-sunlight.png`
- Icons: `Ancestral_Gauntlets.png`
- New Stuff: `#camps`, `#Ancestral`

#### 2026-12-05 — Armor on the ground

Armor dropped on the ground showed the vanilla armor it was cloned from, for example vanilla Amelion
for Ancestral, because each armor form still named the vanilla ground model. The forms of 32 armor sets
were pointed at their own ground, shield and helmet models on 2026-12-04, and Shadowscale and the Gray
Fox bracer, the last two, on 2026-12-05. They were confirmed in game on 2026-12-05.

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

#### [TODO: release date] — beta1 released

[TODO: one line on the last test before the release, as in alpha93.]

---

## Open questions for the user

1. **Release date and the "beta" line.** beta1 is not tagged; the intro and the last milestone have
   `[TODO]` placeholders, and the release highlights still carry the author note on what "beta"
   means for players.
2. **Wall notices: 35 or 32 checked.** The release highlights say "All 35 were checked in game".
   ItemClone (`docs/wall-notices-method.md`, backlog) says 32 were verified in game and the 3 Anvil
   "Solved" notices were closed by the user without an in-game check. The draft follows ItemClone.
3. **Imperial Notice art.** The new notice header (Imperial dragon, "Imperial Notice") is in the
   notices pak and was confirmed in game on 2026-11-22, but the release highlights do not mention
   it. Keep it in the devlog (and add it to the highlights), or drop it?
4. **Ground models: 32 or 35 sets.** The highlights say 32 armor sets. ItemClone says the forms of 35
   sets named the vanilla ground model: the Ancestral family (3 sets) was fixed on its own branch and
   the "other 32 sets" on 2026-12-04. Should the count be 35?
5. **Shadowscale without the Deluxe patch.** The highlights say Shadowscale has its own look "with or
   without the Deluxe Edition patch". The ItemClone backlog (2026-11-09) says standard installs keep
   the Obsidian look from 2026-10-21. No source read settles which is true for beta1, so the
   2026-11-14 milestone describes only the Deluxe side.
6. **Ancient Mithril dragon eyes.** The highlights name the mace, war axe and warhammer. ItemClone
   commit of 2026-11-07 (v5) adds dragon eyes to the battle axe as well. The draft says four weapons.
7. **Grave Ground Cave rock.** The highlights list the rock moved from the Grave Ground Cave entrance
   as beta1 work, but that fix was confirmed in game on 2026-05-21 and shipped in alpha91
   (`overview.html`, alpha91 devlog). Left out of the draft. Is there newer Grave Ground work?
8. **Strid River fire.** The fire was added at Strid River on 2026-11-10, but no source records an
   in-game check of that fire (Smoke Hole, Ice Dragon Clan, Arctic Wolves' Clan and West Kvatch fires
   are confirmed on 2026-11-15). The draft does not claim it.
9. **Floating sleepers.** The MapClone camp handoff notes one ranger floating above a bedroll at Strid
   River and two at West Kvatch (work stopped until the build can change the ground height), while
   the same file says the West Kvatch rangers sleep flat. Not in the highlights' known quirks. Should
   it be a quirk?
10. **RAX torso fix and debug options.** The highlights have a RAX section (torso fix on by default;
    debug settings moved to the options folder). It was outside the listed sources, so no milestone
    was drafted. OOO commits date the README and options change to 2026-11-19. Add a milestone?
11. **Light of Dawn and Ayleid polish (2026-12-01).** ItemClone approved Light of Dawn v27 (tainted
    stage less shiny, color less orange) and Ayleid v43 (hilt gem masks) in game on 2026-12-01, and
    the Ancestral shield back on 2026-12-02. None is in the highlights. Include?
12. **Ocheeva's letter.** MapClone added a Shadowscale letter from Ocheeva to the Cheydinhal Sanctuary
    (confirmed in game 2026-11-22). Not in the highlights. Include?
13. **Blood Golem and Greater Hell Hound names.** The highlights say Blood Golems now show as Blood
    Golem (they showed as Flesh Golem) and Greater Hell Hounds now show their name. No source read
    gives a date for these record changes, so they are only in the intro scope, not a milestone.
14. **Why the rename to Shadowscale.** Sources give the date (2026-11-16) and that the items are the
    same, not the reason. A reason would help the 2026-11-17 milestone.
15. **Creature tracker status.** `creature-tracker.json` (generated 2026-12-05) marks all seven
    creature groups `in_release: true`, `readiness: released`, although beta1 is not released yet.
    The draft treats them as beta1 content only.
16. **Missing screenshots.** No in-game screenshot was found for: Shadowscale armor, Ancient Mithril
    weapons (other than the Heaven's Fury Claymore), the Path of Iron armor stands, the full-detail
    weapon builds, Smoke Hole, Arctic Wolves' Clan Camp, Ice Dragon Clan Camp, and the Ancestral
    gauntlet trim.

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
  `docs\phase9-exterior-foliage-workflow.md` (Grave Ground), MapClone git log since 2026-10-31
  (136 commits, first 2026-11-08 camps audit, last 2026-12-05 Ice Dragon relocation plot). OOO git log
  since 2026-10-31 (19 commits; no camp or creature-name commits).
- **Screenshots and icons:** directory listings of ItemClone `original\UE5_OOO_ArmorReference\`,
  `original\UE5_OOO_WeaponReferences\`, `original\UE5_OOO_ItemsReference\`, SpawnClone
  `original\UE5_OOO_CreatureReference\`, and `docs\item-tracker-assets\`. No image was opened.
- **Gaps:** no ItemClone handoff exists for Heaven's Fury armor, the Heaven's Fury Longsword, the Path
  of Iron objects, Worn Dwemer, Goblin shields before approval, the full-detail sweep, the ground
  models or the Elven fix; those milestones rest on commit messages and `backlog.md`. No SpawnClone
  handoff covers the final Snow Leopard, Tundra Wolf and Arctic Bear rounds or the Bog Ogres; those
  rest on commit messages and the tracker JSON. RAX sources were not read.
