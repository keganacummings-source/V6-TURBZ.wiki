# Enemies

## In short

- Enemies **scale to you, live**. A foe is never below your level, and its health and damage are measured against **your** power. It keeps adjusting the whole time it is alive.
- Every foe rolls its **own** stat line, **traits** and **move kit**. Two Onibi can fight very differently.
- **Rarity** (common → epic) makes a foe tougher, gives it more traits, and makes it drop better loot.
- New gear gives you a **honeymoon**: enemies catch up to your new power over about 5 minutes (3 in Hardcore).

## How scaling works

Enemies don't use fixed numbers. Instead:

- **Health** = how many of *your* average hits it takes to kill.
- **Damage** = what share of *your* max health one clean hit removes.
- **Level** = your level plus an offset.

All three are re-checked four times a second. A level-3 foe that is still alive when you hit level 300 is still a fight, and its health stays at the same percentage when it resizes.

Your power is **smoothed**. When you get stronger, foes catch up over about **5 minutes** (TurboHunt) or **3 minutes** (Hardcore). When you get weaker, they take about **15 minutes** to come back down, so swapping gear in and out doesn't help. Formulas are on [Damage and Formulas](Damage-and-Formulas#enemy-health).

### By kind

| Kind | Health (your hits) | One hit (share of your max HP) | Levels above you | Hardcore health | Hardcore hit | Hardcore levels |
| --- | --- | --- | --- | --- | --- | --- |
| **Animal** | 2 | 5.0% | +0 | 2.4 | 6.8% | +2 |
| **Normal foe** | 3 | 8.5% | +0 | 3.6 | 11.5% | +2 |
| **Minion (summons, bounty spirits)** | 2 | 3.5% | +1 | 2.4 | 4.7% | +3 |
| **Boss** | 10 | 10.5% | +4 | 12 | 14.2% | +6 |
| **Evil witch** | 9 | 9.0% | +3 | 10.8 | 12.2% | +5 |
| **Bounty mark (tier 1)** | 9 | 12.0% | +4 | 10.8 | 16.2% | +6 |
| **Hunter (Wanted 1)** | 3 | 4.2% | +3 | 3.6 | 5.7% | +5 |

- **Rarity** adds +0.75 hits, +1% hit share, +1 level and more speed per step (minions +0.25 hits and +0.3% per step).
- **Growth** slowly raises all three over the game (see below).
- Hit share is capped at 32% of your health.

### Growth

Difficulty also climbs over a whole run. Growth multiplies health and damage by its square root, and adds a level per 0.1 of growth.

|  | TurboHunt | Hardcore |
| --- | --- | --- |
| Formula | 1 + 0.1% × level + 0.8% × bounty tier (max ×1.45) | 1 + 0.25% × level + 4% × nights survived + 2% × bounty tier (max ×2.5) |
| Level 50, tier 5 | ×1.09 | ×1.43 (5 nights) |
| Level 200, tier 15 | ×1.32 | ×2.5 (20 nights) |

### Rarity

Each foe rolls a rarity when it spawns. Higher levels shift the odds up until the mid-hundreds:

| | Level 1 | Level 100 | Level 200+ |
| --- | --- | --- | --- |
| Epic (3) | 4% | 18% | 32% |
| Rare (2) | 10% | 22% | 34% |
| Uncommon (1) | 20% | 28% | 36% |
| Common (0) | 66% | 32% | ~0% |

Bosses are always Epic. Rarity raises toughness, trait count, gear drop chance, drop quality floor and catch chance.

## Enemy stats

Every foe has seven personal stats, rolled from its **element**, its **species** and a little randomness:

- **Health**, **Damage** and **Speed** multipliers.
- **Crit** chance (base 3%, at most 45%).
- **Dodge** chance (at most 35%).
- **Physical resist** and **Spell resist** (each at most 55%).

### By element

| Element | Health | Damage | Speed | Crit | Dodge | Phys. resist | Spell resist | Likes traits | Prefers |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Normal** | ×1 | ×1 | ×1 | 3% | 0% | 0% | 0% | — | melee, ranged |
| **Fire** | ×0.9 | ×1.18 | ×1 | 6% | 0% | 0% | 0% | Brutal, Frenzied | spell, ranged |
| **Water** | ×1.12 | ×0.95 | ×1 | 3% | 0% | 0% | 0% | Regenerating, Spellward | ranged, spell |
| **Earth** | ×1.28 | ×0.92 | ×0.9 | 3% | 0% | 12% | 0% | Armored, Giant | melee, ranged |
| **Air** | ×0.86 | ×1 | ×1.22 | 3% | 8% | 0% | 0% | Swift, Evasive | ranged |
| **Electric** | ×1 | ×1.08 | ×1.15 | 8% | 0% | 0% | 0% | Swift, Brutal | spell, ranged |
| **Ice** | ×1.08 | ×1 | ×0.95 | 3% | 0% | 6% | 6% | Warded, Armored | spell, ranged |
| **Void** | ×0.92 | ×1.22 | ×1 | 3% | 0% | 0% | 10% | Frenzied, Spellward | spell |
| **Light** | ×1 | ×1.05 | ×1 | 3% | 0% | 0% | 12% | Warded, Regenerating | spell |
| **Spirit** | ×0.9 | ×1 | ×1 | 3% | 10% | 0% | 8% | Evasive, Vampiric | spell, ranged |
| **Ghoul** | ×1.15 | ×1.05 | ×1 | 3% | 0% | 0% | 0% | Vampiric, Thorned | melee, spell |

## Enemy traits

Foes roll traits from their species and element preferences (55% of the time), or from the whole list. Traits show as tags on the nameplate and in full on the hover card.

| Trait | Tag on nameplate | Effect |
| --- | --- | --- |
| **Vampiric** | VAMP | Heals 1.5% of its health whenever it lands a hit. |
| **Thorned** | THRN | Returns 12% of the damage it takes to you (at most 4% of your health a hit). |
| **Warded** | WARD | Takes 15% less damage from everything. |
| **Frenzied** | FRNZ | Hits 35% harder below half health. |
| **Swift** | SWFT | 25% faster turns and quicker wind-ups. |
| **Brutal** | BRUT | +15% chance to crit for 1.75x damage. |
| **Regenerating** | REGN | Regains 0.4% of its health every second. |
| **Evasive** | EVAS | +12% chance to dodge your hits. |
| **Armored** | ARMR | Ignores 25% of melee and ranged damage. |
| **Spellward** | SPWD | Ignores 25% of spell damage. |
| **Giant** | GIAN | 30% more health, 10% slower. |

### How many traits

| Kind | Traits |
| --- | --- |
| Animal | 20% chance of 1 |
| Normal foe | its rarity (0–3), and a common foe has a 25% chance of 1 |
| Minion | 1, 35% chance of 2 |
| Boss | 3, 50% chance of 4 |
| Witch | 3 |
| Bounty | 3 + 1 per 3 tiers (at most 7) |
| Hunter | 2 + 1 per 2 Wanted levels (at most 5) |

Hardcore adds +1 to everything but animals. All foes get +1 more per 120 of your levels. The overall maximum is 8.

## Enemy kits

Each foe knows a short list of verses of its element:

- animals: 1 (always melee);
- normal foes and minions: 2–3;
- hunters: 3;
- bosses, witches and bounties: 4.

It favours the forms its element likes (Air prefers ranged, Void prefers spells) and always keeps its signature verse. In a fight it picks a ready move that reaches you, favouring strong ones. The hover card lists a foe's whole kit.

## Monsters

| Monster | Element | Found in | Twist (on top of its element) | Description |
| --- | --- | --- | --- | --- |
| **Onibi** | Fire | Ashen Wastes | damage ×1.1; likes Brutal | A funeral flame that learned a face. |
| **Nobi** | Fire | Ashen Wastes | health ×0.8; speed ×1.25; likes Swift | Small, quick, and already angry. |
| **Hinotama** | Fire | Ashen Wastes | health ×0.85; damage ×1.2 | A fireball with opinions. |
| **Kagaribi** | Fire | Ashen Wastes | health ×1.2; likes Thorned | The watchfire that left its post. |
| **Shizuku** | Water | Tide Reach | health ×1.15; likes Regenerating | One drop, endless patience. |
| **Nami** | Water | Tide Reach | damage ×1.12; likes Frenzied | A wave that stands up. |
| **Uroko** | Water | Tide Reach | +15% phys. resist; likes Armored | Scales without the fish. |
| **Kasa** | Water | Tide Reach | +8% dodge; likes Evasive | An umbrella that rains upward. |
| **Tsuchi** | Earth | Verdant Hollow | health ×1.3; speed ×0.85; likes Giant | Clay that refused the grave. |
| **Kusa** | Earth | Verdant Hollow | likes Regenerating, Thorned | Grass with a grudge. |
| **Yanagi** | Earth | Verdant Hollow | +6% dodge; likes Evasive | Willow hair, no woman under it. |
| **Mokuzu** | Earth | Verdant Hollow | damage ×1.1; likes Vampiric | River weed that learned to hunt. |
| **Yuki** | Ice | Frost Marches | +12% spell resist; likes Warded | A child-shaped winter. |
| **Raiju** | Electric | Ashen Wastes | speed ×1.3; +6% crit; likes Swift | Thunder's pet, off the leash. |
| **Kaze** | Air | Frost Marches | speed ×1.25; +6% dodge | Wind wearing a beak. |
| **Hikari** | Light | Crownfall Citadel, Frost Marches | likes Spellward | A halo that bites. |
| **Yami** | Spirit | Crownfall Citadel, Bone Garden | +10% dodge; likes Evasive, Vampiric | The dark between two lanterns. |
| **Kage** | Void | Void Expanse | +14% dodge; +6% crit; likes Evasive | Your shadow, employed. |
| **Yomi** | Void | Void Expanse | health ×1.2; likes Warded | A door that walks. |
| **Naraku** | Void | Void Expanse | health ×1.35; damage ×1.1; speed ×0.85; likes Giant, Frenzied | The pit grew teeth. |
| **Muma** | Ghoul | Void Expanse, Bone Garden | likes Vampiric | A nun who kept the hunger. |
| **Umoregi** | Earth | Verdant Hollow | health ×1.25; +15% phys. resist; likes Armored, Regenerating | Buried wood, still growing. |
| **Gaikotsu** | Ghoul | Crownfall Citadel, Bone Garden | +18% phys. resist; likes Armored, Thorned | Bones on patrol. |
| **Tide Wisp** | Spirit | Tide Reach | +10% dodge; likes Evasive | Marsh-light with a hook. |
| **Marrow Saintling** | Light | Bone Garden | +15% spell resist; likes Warded, Regenerating | A small saint. Still a problem. |

## Animals

Animals give meat and leather for [crafting](Gathering-and-Crafting) and Hardcore food. Most flee; wolves and boars fight back.

| Animal | Element | Found in | Behaviour | Drops | Description |
| --- | --- | --- | --- | --- | --- |
| **Briar Hare** | Earth | Verdant Hollow, Frost Marches, Crownfall Citadel, Tide Reach | Flees | 1 meat, 1 leather | Quick hide. A little meat. Speed ×1.3. |
| **Tusk Boar** | Earth | Verdant Hollow, Ashen Wastes | Fights back | 2 meat, 1 leather | Charges. Leather if you live. |
| **Glass Stag** | Air | Verdant Hollow, Frost Marches | Flees | 2 meat, 2 leather | The good hide. Speed ×1.2. |
| **Marrow Wolf** | Ghoul | Frost Marches, Bone Garden, Void Expanse | Fights back | 1 meat, 1 leather | Hunts back. Speed ×1.2. |
| **Veil Crow** | Air | Crownfall Citadel, Tide Reach, Bone Garden, Ashen Wastes, Void Expanse | Flees | 1 meat, 1 leather | Feathers, a strip of meat. Speed ×1.35. |

## Respawns and spawns

- In TurboHunt, normal foes respawn **22 s** after dying and bosses **70 s** (a zone can set its own timer). In **Hardcore on the overworld**, every ordinary foe and world boss comes back in **2 minutes**, even if you walk away. Foes in dungeon rifts, shrines, bounties, witch hunts and hunter squads don't respawn.
- New spawns appear near your level: within 5 levels either way in TurboHunt, never below your level − 1 in Hardcore (plus Hardcore threat levels).
- 55% of foes are **ghost-type** spirits with their own look (eyes, horns, tails, glow). Spirit-element foes always are.

## Under the hood

- Every foe's level is at least the level it spawned at, and at least your level + its kind's offset.
- **Designed enemies** (from the [Enemy Designer](Designer-Mode)) use their designer stats, fixed traits plus random extra traits, an exact move list, a level bonus, a loot multiplier and a temperament (hunt, drift or flee). A design can replace a built-in monster everywhere it spawns.
- Foes shown to you are always computed for **your** witch.
- Out in the overworld, 45% of foes are a random kind instead of their camp's, and half of all foes roll a random element (shown in their name, e.g. "Fire Kusa"); their moves and the ghost they leave follow that element.
