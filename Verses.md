# Verses

**Verses** are your attacks, spells, heals and movement skills. There are dozens across 11 elements, covering every fighting style.

## In short

- You start with your class's verses. Each level gives **3 skill points**: open **Verses** (**V**) to unlock more or rank up the ones you have.
- **Ranks** start at 1. Ranks 1–5 each add **+15%** to damage, heals and shields (rank 5 = ×1.6). Past rank 5 each rank adds less, bending toward **×3** at the top rank, **60** (rank 10 ≈ ×1.9, rank 20 ≈ ×2.3, rank 40 ≈ ×2.75). Points spent past rank 60 on an older save are refunded.
- Equip up to **9** verses. Only equipped verses are used, by you and by auto-battle.
- Every verse has an **element**, a **tactic** (how it plays), a **form** (melee, ranged or spell), a **reach** and a **base cooldown**.
- Tapping an equipped verse on the bar opens **Upgrade**, **Move**, **Unequip** and **Cancel**. Drag slots to reorder them; Move + tap another slot swaps the two.

## Reading a verse

| Stat | Meaning |
| --- | --- |
| **Power** | Size of the hit (base damage 6 + 0.42 × power). Also lengthens the cooldown. |
| **Accuracy** | Chance to hit. |
| **Crit** | Base critical chance. |
| **Priority** | Speeds up the cooldown (0.08 s per point). Priority-2 verses can be cast while **silenced**. |
| **Effect** | Status left on the target. See [Status Effects](Status-Effects). |
| **Reach** | How far the verse reaches, in pixels (32 px = 1 tile). Foes can never reach past 240 px. |
| **Base cooldown** | Seconds between casts with no Swift, Focus, Magic skill or Haste. See [Damage and Formulas](Damage-and-Formulas#cooldowns). |

### Forms

- **Melee**: close quarters only. It works **within 2 tiles (64 px) or less** of the foe, never farther; the reach is set by the verse alone (32–64 px), blinks and lunges included. Long Reach, Far Sight and other range bonuses never stretch it. ×1.35 damage, 20% shorter cooldown, adds your weapon, and **ignores all of the target's armor and defenses** (see [Damage and Formulas](Damage-and-Formulas#step-3-armor-exposure-and-resistance)).
- **Ranged**: always beyond melee, at least **96 px (3 tiles)** and up to 340 px, adds your weapon, reduced by armor. Each ranged verse has a style:
  - **volley** fires 3 shots at 55% each;
  - **fast** is the plain style;
  - **long** adds +48 px of reach.
- **Spell**: always beyond melee, at least **96 px (3 tiles)** and typically 140–290 px, pure damage. Ignores the type chart, gear elements and armor. Scales with Magic skill (×1.45, +2.5% per level). Cooldown ×1.35, shortened by Magic and Focus.

### Tactics

| Tactic | Shape | Notes |
| --- | --- | --- |
| **Strike** | Fast hit in front | The plain attack. |
| **Heavy** | Slow, powerful hit | ×1.7 damage, ×1.7 cooldown. Locks you for 0.62 s. |
| **Channel** | Sustained beam | ×1.25 damage, ×1.7 cooldown. Locks you for 1.15 s. |
| **Blink** | Teleport 96 px | Steered by movement keys. Hops walls, hits within 72 px of landing for 0.55×. Breaks root and soak. Evade window 0.45 s. |
| **Lunge** | Charge 104 px | Steered by movement keys. Hits within 64 px, then springs back. Evade window 0.42 s. |
| **Dash** | Burst ~96 px | Steered by movement keys. Evade window 0.42 s. Clips the nearest foe for 0.6×. |
| **Roll** | Roll 48–88 px | Evade window 0.45 s. Partial cover reduces damage by distance. |
| **Heal** | Self | Restores (18 + 0.45 × power) × rank bonus. Cooldown ≥ 3.2 s. |
| **Ward** | Self | Invulnerable for 3 s + a shield of (12 + power) × rank bonus. Cooldown ≥ 5.5 s. |
| **Surge** | Self | Speed and crit buff. Cooldown ≥ 8 s. |
| **Aura** | Self toggle | Slot one, cast to switch on/off. Holds back 8–18% of your max health while active. Up to 3 at once, total cost capped at 60%. |

### Move shapes and reach bands

Verses vary much more than their tactic alone. Each has a shape with its own reach and ±20% twist:

| Shape | Reach band |
| --- | --- |
| Melee jab | 36–72 px |
| Blink / Lunge | 96–104 px travel + hit zone |
| Spell | 140–290 px |
| Ranged / Volley | 130–340 px |

Longer reach means a longer base cooldown (`moveCdFactor`). Signature verses have hand-set values. The Verses panel shows each verse's live reach and cooldown at your current ranks.

### Move signatures

Every verse has its own visual layer:

- a **cast flourish** and an **impact flourish** (pillar, shockwave, shards, cross, sigil, implosion, spike crown);
- an **accent colour**, per-verse projectile size and trail tint;
- sometimes a **companion** that spirals around the shot;
- a **status overlay** showing what it does: sleep Zs, rising roots, silence rune, flame ring, splash, gloom smoke, exposed reticle, sparks, drain motes.

A **weapon imbue** (from Legendary gear with the weapon's signature FX) adds an extra layer to every verse you cast.

### Auras

Slot an Aura verse and cast it to toggle it on or off. While on, it reserves a share of your max health (8–18% per aura; combined total capped at 60%). Up to 3 auras at once. The **Aura Ease** enchantment cuts the cost.

| Aura | Effect |
| --- | --- |
| **Aegis** | Flat damage reduction while active. |
| **Thorns** | Returns a share of damage taken to the nearest foe. |
| **Bloom** | Slow health regen while out of combat (TurboHunt). |
| **Fury** | +% damage bonus. |
| **Farsight** | Increases the reach of ranged verses and spells (melee reach is fixed). |
| **Spirit Lure** | +% catch chance. |
| **Harvest** | +% gathering yield. |
| **Gold** | +% kyo from kills. |
| *(and more)* | Each costs 8–18% of your max health. |

## The Starfall batch

Seventeen verses with animations of their own — falling stars, leaping lightning, whirlwinds, pillars, shockwave rings, boomerangs, hail, ground fissures, rune circles, grasping hands, waves and blooms. Many hit more than one foe:

- **Splash:** foes near the target take part of the hit.
- **Nova:** every foe within reach of *you* is hit (85%).
- **Chain:** the verse leaps from foe to foe, weaker each jump.
- **Boomerang:** it cuts on the way out and again on the way back.

The verse's card in the Loadout shows the exact area numbers. Ghosts that know these verses use them the same way.

| Verse | Element | Tactic | Animation | Power | Effect | Area | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Starfall** | Fire | Channel | Meteor | 64 | Burn | splash 70px at 50% | Pull a burning star down on them. Everything close burns too. |
| **Chain Bolt** | Electric | Strike | Chain | 38 | Spark | chains to 3 more within 150px, 65% per jump | A bolt that leaps to three more foes, weaker each jump. |
| **Gale Vortex** | Air | Strike | Vortex | 40 | Root | splash 60px at 45% | A whirlwind that pins everything near the target. |
| **Sun Pillar** | Light | Channel | Pillar | 60 | Expose | splash 44px at 50% | A column of noon bursts from the ground under them. |
| **Frost Obelisk** | Ice | Heavy | Pillar | 68 | Root | splash 40px at 45% | An obelisk of ice spears up and freezes their feet. |
| **Grave Nova** | Spirit | Strike | Nova | 34 | Gloom | hits every foe within 90px of you (85%) | A ring of grave-chill rolls out and hits every foe around you. |
| **Ember Ring** | Fire | Strike | Nova | 30 | Burn | hits every foe within 80px of you (85%) | You flare. Every foe close to you catches. |
| **Moon Boomerang** | Air | Strike | Boomerang | 32 | — | returns for a 60% second cut | A crescent that cuts on the way out and again on the way back. |
| **Bone Boomerang** | Normal | Strike | Boomerang | 30 | Spark | returns for a 50% second cut | A thrown rib that rattles back to your hand. |
| **Hail Barrage** | Ice | Strike | Barrage | 40 | Sleep | splash 56px at 40% | Hail pours onto them and everything beside them. |
| **Rift Fissure** | Earth | Heavy | Fissure | 62 | Root | splash 44px at 50% | Split the ground to them. Spikes come up along the crack. |
| **Hex Sigil** | Void | Channel | Sigil | 56 | Silence | splash 64px at 50% | A circle of runes draws itself under them, then goes off. |
| **Phantom Hands** | Spirit | Strike | Spectral | 44 | Leech | — | The dead reach up through the floor and take a sip. |
| **Grave Grasp** | Ghoul | Strike | Spectral | 46 | Root | — | Cold hands close on their ankles and hold. |
| **Undertow** | Water | Strike | Wave | 46 | Soak | splash 50px at 50% | A wave rolls out and drags at everyone it reaches. |
| **Thorn Bloom** | Earth | Strike | Bloom | 40 | Root | splash 50px at 40% | A thorn flower opens under them and grabs the ring. |
| **Prism Bloom** | Light | Strike | Bloom | 38 | Expose | — | Shards of light unfold like petals and open their guard. |
| **Orbit Strike** | Air | Strike | Vortex | 54 | Expose | — | Circle the enemy in a tight arc. Land the full loop undamaged and the finishing cut always crits. |
| **Grave Circle** | Spirit | Strike | Vortex | 50 | Gloom | — | Walk a slow ring around them. An unbroken orbit seals the curse and crits. |
| **Ember Spin** | Fire | Strike | Vortex | 52 | Burn | — | Spin a burning path around the target. Complete the ring and ignite — guaranteed. |
| **Storm Lattice** | Electric | Strike | Chain | 46 | Spark | chains to 4 more within 130px, 80% per jump | A lattice of bolts that leaps across five foes. |
| **Thunder Glyph** | Electric | Channel | Sigil | 62 | Spark | splash 52px at 40% | Draw a glyph and let it strike four times. |
| **Requiem** | Spirit | Strike | Spectral | 40 | Gloom | hits every foe within 104px of you (85%); returns for a 60% second cut | The choir sings in a ring, then sings again. |
| **Storm Volley** | Air | Strike | Barrage | 30 | — | splash 48px at 50% | Six arrows in a fan; the far ones still bite. |
| **Shockwave Palm** | Normal | Heavy | Wave | 60 | Expose | splash 70px at 55% | One palm so heavy the air behind them breaks. |
| **Skullsplitter** | Fire | Heavy | Meteor | 88 | Expose | splash 40px at 50% | Raise the axe high and bring it down through the guard. |
| **Firestorm** | Fire | Channel | Meteor | 40 | Burn | splash 64px at 60% | Meteors fall in waves around the target. |
| **Tsunami** | Water | Strike | Wave | 50 | Soak | splash 80px at 70% | A wall of water that rolls over everything in front of it. |
| **Whirlpool** | Water | Strike | Vortex | 28 | Soak | hits every foe within 70px of you (85%) | A whirlpool that keeps pulling, hit after hit. |
| **Gale Blades** | Air | Strike | Boomerang | 30 | — | returns for a 60% second cut | Four wind blades that boomerang back. |
| **Boulder Toss** | Earth | Strike | Meteor | 64 | Root | splash 70px at 60% | Rip up a boulder and throw it. It shatters on landing. |
| **Daybreak** | Light | Strike | Nova | 46 | Expose | hits every foe within 96px of you (85%); returns for a 60% second cut | The sun rises in a ring around you, twice. |
| **Event Horizon** | Void | Channel | Vortex | 44 | Gloom | splash 66px at 60% | A small black hole that chews everything near it. |
| **Judgment Bell** | Light | Strike | Pillar | 34 | Silence | hits every foe within 92px of you (85%) | A bell rings out over everyone close and silences them. |
| **Jackpot** | Normal | Strike | Barrage | 18 | — | — | Seven coins, fired so fast they sound like one. |
| **Voodoo Doll** | Spirit | Strike | Sigil | 24 | Gloom | — | Pins in the doll, one at a time. |
| **Hemorrhage** | Ghoul | Channel | Bloom | 58 | Leech | hits every foe within 88px of you (85%) | Open every vein close by. |
| **Lullaby** | Air | Strike | Wave | 20 | Sleep | hits every foe within 96px of you (85%) | A soft tune that puts a whole ring to sleep. |
| **Divine Smite** | Light | Heavy | Pillar | 70 | Expose | splash 56px at 60% | A pillar of light follows the blade down. |
| **Feather Storm** | Light | Strike | Barrage | 24 | Expose | splash 56px at 50% | A storm of razor feathers falling around the target. |
| **Crownfall** | Light | Strike | Meteor | 52 | Silence | splash 72px at 65% | A golden crown falls from the sky and shatters. |
| **Sob Wave** | Water | Strike | Wave | 30 | Soak | hits every foe within 90px of you (85%) | One sob, and a wave rolls out around her. |
| **Monsoon** | Water | Channel | Barrage | 22 | Soak | splash 70px at 50% | The sky cries with her: five falling waves. |
| **Heartbreak** | Water | Heavy | Bloom | 66 | Gloom | hits every foe within 80px of you (85%); returns for a 50% second cut | Everything she held in, all at once. |
| **Arc Prism** | Electric | Strike | Fork | 52 | Spark | chains to 2 more within 140px, 80% per jump | Arcanist signature. A prism that splits and forks across three paths. |
| **Spell Pulse** | Electric | Strike | Bloom | 34 | Spark | hits every foe within 88px of you (85%) | Arcanist starter. A radial burst of arcane force — pushes nearby foes back. |
| **Overcharge** | Electric | Heavy | Meteor | 58 | Spark | returns for a 90% second cut | Arcanist bonus. Build up charge and release it — the delayed hit lands twice as hard. |
| **Mana Flood** | Electric | Channel | Barrage | 24 | Spark | — | Arcanist bonus. Spend mana freely: a rapid torrent of bolts for 2 seconds. |
| **Ruin Strike** | Void | Heavy | Meteor | 72 | Expose | splash 80px at 70% | Ruinmage signature. A single massive void detonation. Reload is slow. |
| **Annihilate** | Void | Heavy | Meteor | 88 | Expose | splash 110px at 60% | Ruinmage bonus. The biggest spell in any book. Needs a long wind-up. |
| **Veil Song** | Spirit | Strike | Orbit | 46 | Expose | chains to 3 more within 130px, 78% per jump | Veilsinger signature. A resonant note that bounces between nearby foes. |
| **Final Crescendo** | Spirit | Heavy | Wave | 64 | Expose | hits every foe within 160px of you (85%); returns for a 45% second cut | Veilsinger bonus. The final note — a wave that slams every foe on screen. |
| **Echo Pulse** | Spirit | Strike | Bloom | 26 | Expose | returns for a 70% second cut | Veilsinger bonus. An echo of the last spell you cast, rebounding back. |
| **Ember Blast** | Fire | Strike | Meteor | 54 | Burn | splash 64px at 60% | Embermage signature. A concentrated fireball that ignites on impact and lingers. |
| **Ash Pulse** | Fire | Strike | Bloom | 28 | Burn | hits every foe within 84px of you (85%) | Embermage starter. A ring of hot ash pulses outward. |
| **Pyroclasm** | Fire | Heavy | Meteor | 76 | Burn | splash 104px at 65% | Embermage bonus. A volcanic detonation. Sets everything in range alight. |
| **Fire Torrent** | Fire | Channel | Barrage | 22 | Burn | — | Embermage bonus. A rapid torrent of fireballs sprays forward. |
| **Tide Crash** | Water | Strike | Wave | 50 | Soak | chains to 2 more within 130px, 80% per jump | Tidewitch signature. A crashing wave that rolls forward and soaks everything it crosses. |
| **Deluge** | Water | Strike | Wave | 36 | Soak | hits every foe within 96px of you (85%) | Tidewitch starter. Open the floodgates — water fills a wide ring. |
| **Undertow Surge** | Water | Heavy | Meteor | 62 | Soak | splash 98px at 70% | Tidewitch bonus. A massive undertow pulls all nearby foes into the blast. |
| **Stone Call** | Earth | Heavy | Meteor | 56 | Root | splash 72px at 65% | Stonecaller signature. A boulder called from the ground — roots whatever it lands on. |
| **Quake Burst** | Earth | Heavy | Meteor | 68 | Root | splash 108px at 60% | Stonecaller bonus. The ground cracks in a wide circle, rooting everything inside. |
| **Landslide** | Earth | Channel | Barrage | 26 | Root | — | Stonecaller bonus. A torrent of stones rains down, each one rooting on contact. |
| **Storm Fury** | Air | Channel | Barrage | 24 | — | — | Stormwitch bonus. Unleash a storm — eight bolts in two seconds, sweeping across the field. |
| **Cyclone Burst** | Air | Heavy | Bloom | 58 | — | hits every foe within 100px of you (85%); returns for a 40% second cut | Stormwitch bonus. Compress the storm into one place, then release it. |
| **Blizzard** | Ice | Channel | Barrage | 28 | — | — | Frostweaver bonus. A sustained blizzard bombards the area with ice. |
| **Glacial Burst** | Ice | Heavy | Meteor | 72 | — | splash 88px at 65%; returns for a 50% second cut | Frostweaver bonus. A glacial spike erupts, shattering into shards on impact. |
| **Radiant Burst** | Light | Strike | Bloom | 52 | Expose | splash 60px at 70% | Radiant signature. A burst of pure light — never misses, always exposes. |
| **Nova Lance** | Light | Heavy | Orbit | 66 | Expose | chains to 5 more within 160px, 75% per jump | Radiant bonus. A single lance of pure light that pierces every foe in a line. |
| **Death Pulse** | Ghoul | Strike | Bloom | 36 | Gloom | hits every foe within 88px of you (85%) | Gravemage starter. A pulse of death energy radiates outward. |
| **Death Storm** | Ghoul | Heavy | Meteor | 62 | Gloom | splash 100px at 65% | Gravemage bonus. A storm of death magic crashes down on every foe nearby. |

## Coverage: what every element can do

However you build, your element can look after itself. Every one of the eleven has at least one
verse that **drains** (takes life back off what it hits), one that **mends**, one that **wards**,
one that **cleanses** an affliction off you, and at least one way to **close a gap or break off**.

That was not always true. Fire had no drain at all, ten of the eleven elements had no cleanse, and
Electric could not mend — the **Wellspring batch** fills those holes, one element at a time rather
than from a template, so a Fire drain is close work and an Air drain reaches across the field.

What is deliberately **not** spread evenly is control. **Root** is Earth's, **Sleep** is Ice's,
**Gloom** belongs to the Void and the dead, **Burn** to Fire, **Soak** to Water, **Spark** to
Electric. Giving every element every control would make them all the same, so those stay signature
— it is the reason to pick one element over another.

## Verse ranks and spending points

Points go in one at a time from the Verses window (V), or use **Auto-level** to spend the lot at
once. It always tops up whichever verse is furthest behind, so the set comes up evenly instead of
one verse running away with every point. On the **Loadout** tab it spends across the verses on your
bar; on **Library**, across every verse you know. Anything already at the top rank is skipped, and
if everything is capped the points stay in your pocket.

## All verses

| Verse | Element | Tactic | Form | Power | Accuracy | Crit | Priority | Effect | Reach | Base cooldown | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Air It Out** | Air | Heal | Spell | 0 | 100% | 0% | 4 | Cleanse | 40 | 3.2s | One hard gust through you and whatever was clinging on is somewhere downwind. |
| **Banshee Howl** | Air | Strike | Spell | 46 | 90% | 10% | 2 | Gloom | 252 | 1.22s | Fear in a clean note. |
| **Banshee Reel** | Air | Strike | Ranged (fast) | 40 | 96% | 12% | 3 | Gloom | 177 | 0.75s | A dancing cut that arrives early. |
| **Bounce Cut** | Air | Strike | Ranged (volley) | 30 | 98% | 18% | 3 | — | 132 | 0.64s | Moonhopper starter. A cut on the bounce. |
| **Call the Gale** | Air | Channel | Spell | 0 | 100% | 0% | 3 | — | 135 | 0.53s | Get a wind up that nobody stands straight in. Everything caught is thrown open; the ground is pinned under it. |
| **Chorus** | Air | Strike | Spell | 28 | 100% | 8% | 1 | Gloom | 263 | 1.05s | Songweaver starter. The chorus hits everyone in the ring. |
| **Crater Crash** | Air | Heavy | Melee | 54 | 88% | 14% | 0 | Root | 60 | 1.95s | Hop to the moon and land on them. |
| **Crescendo** | Air | Strike | Spell | 26 | 100% | 8% | 1 | Gloom | 194 | 1.02s | Each note louder than the last, four in all. |
| **Crow Hop** | Air | Blink | Melee | 14 | 100% | 12% | 3 | — | 64 | 0.37s | A bird-step. The nick is a feather. |
| **Crow Shot** | Air | Strike | Ranged (long) | 48 | 90% | 22% | 1 | — | 314 | 1s | Pathfinder starter. One careful shot. It looks for the eye. |
| **Cyclone** | Air | Strike | Ranged (long) | 50 | 94% | 14% | 2 | — | 180 | 0.95s | Outrider signature. A fast tearing wind. |
| **Cyclone Burst** | Air | Heavy | Spell | 58 | 88% | 18% | 0 | — | 100 | 2.03s | Stormwitch bonus. Compress the storm into one place, then release it. |
| **Dance Step** | Air | Dash | Melee | 8 | 100% | 12% | 3 | — | 40 | 1.6s | Songweaver starter. A dance step out of the measure. |
| **Dread Ballad** | Air | Channel | Spell | 54 | 92% | 8% | 1 | Gloom | 220 | 1.82s | Songweaver signature. A verse that unsettles the ring. |
| **Fleetfoot** | Air | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Run far faster for four seconds. |
| **Flip** | Air | Roll | Melee | 8 | 100% | 16% | 3 | — | 64 | 2.6s | Moonhopper starter. Flip out of the hit. |
| **Gale Blades** | Air | Strike | Ranged (long) | 30 | 96% | 16% | 2 | — | 293 | 0.72s | Four wind blades that boomerang back. |
| **Gale Dash** | Air | Dash | Melee | 14 | 100% | 10% | 3 | — | 40 | 1.6s | Ride the wind forward and nick anything you pass. |
| **Gale Vortex** | Air | Strike | Spell | 40 | 92% | 8% | 1 | Root | 227 | 1.23s | A whirlwind that pins everything near the target. |
| **Gale Ward** | Air | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Stormwitch starter. A rotating wind shield deflects the next hit. |
| **Ghost Gust** | Air | Strike | Ranged (fast) | 38 | 96% | 14% | 3 | — | 260 | 0.73s | A fast cutting gust. |
| **Ghost Step** | Air | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | The witch moves like a haunt for a few seconds. |
| **Gull Rush** | Air | Lunge | Melee | 30 | 94% | 14% | 2 | — | 64 | 0.58s | Dive in on a screech, clip them, wheel out. |
| **Gust Blink** | Air | Blink | Spell | 14 | 100% | 8% | 3 | — | 125 | 0.63s | Stormwitch starter. A burst of wind propels her to a new spot. |
| **Gust Roll** | Air | Roll | Melee | 8 | 100% | 10% | 3 | — | 64 | 2.6s | Outrider starter. The wind rolls you out of the blow. |
| **Hop Dash** | Air | Dash | Melee | 10 | 100% | 14% | 3 | — | 40 | 1.6s | Moonhopper starter. Another hop. They still haven't pinned you. |
| **Hunter's Mark** | Air | Strike | Ranged (fast) | 0 | 100% | 0% | 2 | — | 179 | 0.39s | Marks every foe around the witch: Exposed for six seconds. |
| **Hunter's Trap** | Air | Strike | Ranged (fast) | 36 | 96% | 10% | 1 | Root | 175 | 0.87s | A snare arrow that pins the target and everyone beside it. |
| **Jetstream** | Air | Dash | Melee | 26 | 100% | 12% | 3 | — | 40 | 1.6s | Ride the jetstream and cut a line through the pack. |
| **Lullaby** | Air | Strike | Spell | 20 | 96% | 0% | 1 | Sleep | 96 | 0.93s | A soft tune that puts a whole ring to sleep. |
| **Lunar Barrage** | Air | Strike | Ranged (fast) | 22 | 96% | 20% | 2 | — | 215 | 0.63s | Moonbeam kicks from above, three hops in a row. |
| **Marking Flare** | Air | Strike | Ranged (long) | 26 | 100% | 8% | 2 | Expose | 293 | 0.68s | Pathfinder starter. A flare that opens the guard for the volley. |
| **Moon Boomerang** | Air | Strike | Ranged (fast) | 32 | 94% | 16% | 2 | — | 208 | 0.75s | A crescent that cuts on the way out and again on the way back. |
| **Moon Hook** | Air | Strike | Ranged (fast) | 32 | 94% | 18% | 2 | — | 280 | 0.75s | A hooked cut that lifts them. |
| **Moon Hop** | Air | Blink | Melee | 24 | 98% | 18% | 3 | — | 64 | 0.46s | Moonhopper signature. A huge hop that lands on their head. |
| **Moon Kick** | Air | Lunge | Melee | 38 | 90% | 16% | 1 | — | 64 | 0.71s | Moonhopper starter. A kick from too far away. |
| **Orbit Strike** | Air | Strike | Melee | 54 | 90% | 40% | 0 | Expose | 64 | 0.92s | Circle the enemy in a tight arc. Land the full loop undamaged and the finishing cut always crits. |
| **Over the Hill** | Air | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Outrider starter. Already gone. Faster for a few seconds. |
| **Piercing Volley** | Air | Strike | Ranged (fast) | 46 | 94% | 14% | 1 | Expose | 330 | 0.98s | Pathfinder signature. Arrows that punch through armor. |
| **Pirouette** | Air | Roll | Melee | 10 | 100% | 10% | 3 | — | 64 | 2.6s | Spin out of the blow with a flick of steel. |
| **Range Step** | Air | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Pathfinder starter. Two steps back, still on the string. |
| **Reed Lunge** | Air | Lunge | Melee | 26 | 90% | 12% | 2 | — | 64 | 0.54s | Dash in, nick, spring back. It can snag. |
| **Reed Slash** | Air | Strike | Melee | 34 | 98% | 20% | 3 | — | 60 | 0.55s | A whip-fast cut. Always first. |
| **Rest Note** | Air | Heal | Spell | 32 | 100% | 0% | 2 | Mend | 40 | 3.2s | Songweaver starter. The quiet bar. It mends. |
| **Rider's Cut** | Air | Strike | Melee | 38 | 96% | 18% | 2 | — | 48 | 0.65s | Outrider starter. Taken at full tilt, without breaking stride. |
| **Slipstream** | Air | Dash | Melee | 12 | 100% | 12% | 3 | — | 40 | 1.6s | Outrider starter. Dash on the slipstream and nick what you pass. |
| **Spur Kick** | Air | Lunge | Melee | 34 | 92% | 12% | 1 | Expose | 64 | 0.68s | Outrider starter. Close the gap with a heel and leave them open. |
| **Storm Fury** | Air | Channel | Spell | 24 | 98% | 10% | 1 | — | 172 | 1.25s | Stormwitch bonus. Unleash a storm — eight bolts in two seconds, sweeping across the field. |
| **Storm Volley** | Air | Strike | Ranged (long) | 30 | 92% | 12% | 1 | — | 289 | 0.8s | Six arrows in a fan; the far ones still bite. |
| **Storm Volley** | Air | Strike | Spell | 36 | 96% | 12% | 1 | — | 174 | 1.17s | Stormwitch signature. Three air bolts fired in a rapid spread. |
| **Tail Strike** | Air | Strike | Ranged (long) | 36 | 96% | 16% | 2 | — | 323 | 0.79s | Outrider starter. A shot loosed without slowing down. |
| **Thin the Air** | Air | Strike | Ranged (fast) | 32 | 96% | 12% | 2 | Leech | 190 | 0.75s | Takes the breath out of them from across the field and gives you theirs. Quick, light, and it reaches. |
| **Verse Hook** | Air | Strike | Spell | 36 | 96% | 10% | 2 | Gloom | 278 | 1.07s | Songweaver starter. A hooked note that unsettles. |
| **Wind Lance** | Air | Strike | Spell | 44 | 92% | 10% | 1 | — | 188 | 1.29s | Stormwitch starter. A piercing lance of compressed air. |
| **Wind Mend** | Air | Heal | Spell | 28 | 100% | 0% | 2 | Mend | 40 | 3.2s | Stormwitch starter. The wind clears the head and mends the body. |
| **Wind Pin** | Air | Strike | Ranged (volley) | 34 | 94% | 10% | 1 | Root | 147 | 0.85s | Pathfinder starter. An arrow that nails their foot to the ground. |
| **Wind Scythe** | Air | Strike | Melee | 44 | 92% | 16% | 1 | — | 64 | 0.77s | A wide reaping arc that catches the neighbours. |
| **Aegis Quake** | Earth | Heavy | Melee | 58 | 90% | 8% | 0 | Root | 56 | 2.03s | Slam the shield three times; the ground ripples out each time. |
| **Barrow Maul** | Earth | Heavy | Melee | 78 | 78% | 8% | 0 | Root | 60 | 2.41s | A stone mallet that pins them to the barrow. |
| **Boulder Toss** | Earth | Strike | Ranged (volley) | 64 | 84% | 10% | 0 | Root | 146 | 1.26s | Rip up a boulder and throw it. It shatters on landing. |
| **Briar Cathedral** | Earth | Heavy | Melee | 54 | 86% | 8% | 0 | Root | 58 | 1.95s | The garden stands up and grabs. |
| **Briar Roll** | Earth | Roll | Melee | 10 | 100% | 6% | 3 | — | 64 | 2.6s | A thorn nick on the way through. Not a kill. |
| **Bulwark Charge** | Earth | Lunge | Melee | 40 | 92% | 6% | 1 | Expose | 64 | 0.73s | Charge behind the shield, cracking guards, then brace. |
| **Bulwark Ward** | Earth | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Bulwark starter. The shield drinks the next blow. |
| **Coffin Thorn** | Earth | Strike | Melee | 46 | 90% | 10% | 1 | — | 36 | 0.78s | A thorn from the lid. |
| **Crash Down** | Earth | Lunge | Melee | 72 | 82% | 10% | 1 | Root | 160 | 1.02s | Sprint at them and land like a stone dropped from height. The ground cracks. |
| **Crypt Spore** | Earth | Strike | Ranged (fast) | 28 | 95% | 6% | 1 | Sleep | 182 | 0.78s | Dust that makes eyelids heavy. |
| **Dust Strike** | Earth | Strike | Melee | 48 | 86% | 8% | 1 | Expose | 64 | 0.8s | Kick the field into the air and put your weight behind it in the same motion. |
| **Earth Ward** | Earth | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Stonecaller starter. Wrap the body in packed earth. Blocks the next hit. |
| **Grave Hammer** | Earth | Heavy | Melee | 78 | 78% | 8% | 0 | Root | 64 | 2.41s | A heavy windup. You cannot weave through it. |
| **Grave Quake** | Earth | Strike | Spell | 50 | 88% | 10% | 0 | Expose | 130 | 1.49s | The floor takes a side. |
| **Grave Root** | Earth | Strike | Ranged (long) | 34 | 100% | 4% | 0 | Root | 306 | 0.93s | Pins feet to the barrow. |
| **Ground Step** | Earth | Blink | Spell | 12 | 100% | 6% | 3 | Root | 161 | 0.6s | Stonecaller starter. Sink into the stone and surface nearby. |
| **Hill Drop** | Earth | Heavy | Melee | 76 | 78% | 8% | 0 | Root | 64 | 2.37s | Earthshaker starter. A hill's worth of stone, on their head. |
| **Landslide** | Earth | Surge | Melee | 0 | 100% | 0% | 4 | — | 40 | 8s | Let the hill take you downhill for a while. There is no stopping politely. |
| **Landslide** | Earth | Channel | Spell | 26 | 96% | 8% | 1 | Root | 146 | 1.29s | Stonecaller bonus. A torrent of stones rains down, each one rooting on contact. |
| **Quake** | Earth | Strike | Melee | 32 | 100% | 6% | 1 | Root | 64 | 0.66s | Earthshaker starter. Stomp. Everyone close loses their footing. |
| **Quake Burst** | Earth | Heavy | Spell | 68 | 84% | 16% | 0 | Root | 179 | 2.22s | Stonecaller bonus. The ground cracks in a wide circle, rooting everything inside. |
| **Rampart** | Earth | Strike | Melee | 36 | 96% | 6% | 2 | Expose | 44 | 0.63s | Bulwark starter. A short plated punch that cracks the guard. |
| **Rift Fissure** | Earth | Heavy | Melee | 62 | 86% | 8% | 0 | Root | 58 | 2.11s | Split the ground to them. Spikes come up along the crack. |
| **Rock Spike** | Earth | Strike | Spell | 40 | 94% | 10% | 1 | Root | 200 | 1.23s | Stonecaller starter. A spike of stone punches up from below. |
| **Root Cleave** | Earth | Strike | Melee | 44 | 92% | 10% | 1 | Root | 56 | 0.77s | A cleaver of black root. It binds as it cuts. |
| **Root Step** | Earth | Lunge | Melee | 28 | 88% | 8% | 1 | Root | 64 | 0.62s | Earthshaker starter. The roots drag you in and hold them. |
| **Root Tithe** | Earth | Strike | Ranged (fast) | 50 | 90% | 6% | 0 | Leech | 184 | 1.11s | Fine roots find a vein and drink slowly. Heavy and unhurried, like everything the ground does. |
| **Root Ward** | Earth | Ward | Spell | 0 | 100% | 0% | 2 | Shell | 40 | 5.5s | Roots stand between the witch and the blow. |
| **Sandstorm** | Earth | Channel | Spell | 0 | 100% | 0% | 3 | — | 168 | 0.53s | Bring the ground up into the sky. It scours what it catches and nobody can aim in it, which includes you. |
| **Scree Slide** | Earth | Dash | Melee | 0 | 100% | 0% | 5 | — | 40 | 1.6s | Ride the loose stone sideways. Ugly, fast, and hard to follow. |
| **Settle** | Earth | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Stand still, let it run down into the ground, and let the ground keep it. |
| **Shield Bash** | Earth | Heavy | Melee | 58 | 92% | 6% | 1 | Root | 40 | 1.89s | Bulwark signature. A shield to the face roots them in place. |
| **Shield Rush** | Earth | Lunge | Melee | 32 | 90% | 8% | 1 | Root | 64 | 0.66s | Bulwark starter. Charge with the shield up and pin them. |
| **Stone Call** | Earth | Heavy | Spell | 56 | 88% | 12% | 0 | Root | 265 | 1.99s | Stonecaller signature. A boulder called from the ground — roots whatever it lands on. |
| **Stone Knuckle** | Earth | Strike | Melee | 40 | 96% | 12% | 2 | Expose | 40 | 0.67s | A fist wrapped in grave stone. It cracks the guard. |
| **Stone Mend** | Earth | Heal | Spell | 30 | 100% | 0% | 2 | Mend | 40 | 3.2s | Stonecaller starter. Draw the earth's strength inward. Steady mend. |
| **Stone Ward** | Earth | Ward | Spell | 0 | 100% | 0% | 2 | Shell | 40 | 5.5s | Earthshaker starter. A slab between you and the hit. |
| **Tectonic Fury** | Earth | Heavy | Melee | 54 | 86% | 8% | 0 | Root | 64 | 1.95s | Three quakes, each wider than the last. |
| **Tectonic Slam** | Earth | Heavy | Melee | 86 | 78% | 8% | 0 | Root | 64 | 2.56s | Earthshaker signature. The ground breaks under them. |
| **Thorn Answer** | Earth | Strike | Ranged (long) | 26 | 96% | 10% | 2 | Root | 257 | 0.68s | Roots bite the striker if you do not slip. |
| **Thorn Bloom** | Earth | Strike | Spell | 40 | 94% | 8% | 1 | Root | 230 | 1.23s | A thorn flower opens under them and grabs the ring. |
| **Wall Drop** | Earth | Heavy | Melee | 70 | 80% | 8% | 0 | Root | 60 | 2.26s | Bulwark starter. Drop the shield like a falling gate. |
| **Widow Vine** | Earth | Strike | Spell | 50 | 88% | 12% | 0 | Root | 166 | 1.49s | Binds, then tightens. |
| **Arc Blink** | Electric | Blink | Melee | 18 | 100% | 10% | 3 | Spark | 64 | 0.41s | Ride a lightning arc to their side. |
| **Arc Blink** | Electric | Blink | Spell | 12 | 100% | 6% | 3 | Spark | 141 | 0.6s | Arcanist starter. Step through an arc to reposition behind the last cast target. |
| **Arc Bolt** | Electric | Channel | Spell | 64 | 90% | 12% | 0 | Spark | 210 | 2.14s | Spellweaver signature. A long-charged bolt that chains sparks. |
| **Arc Hook** | Electric | Strike | Melee | 46 | 90% | 12% | 1 | Spark | 56 | 0.78s | A hooked blade that arcs to two more foes. |
| **Arc Prism** | Electric | Strike | Spell | 52 | 96% | 14% | 1 | Spark | 205 | 1.41s | Arcanist signature. A prism that splits and forks across three paths. |
| **Arc Step** | Electric | Dash | Melee | 0 | 100% | 0% | 5 | — | 40 | 1.6s | Jump the gap the way a spark does: along the shortest path, whether or not it is dignified. |
| **Chain Bolt** | Electric | Strike | Spell | 38 | 95% | 10% | 2 | Spark | 203 | 1.1s | A bolt that leaps to three more foes, weaker each jump. |
| **Coolant Ward** | Electric | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Engineer starter. Vent the coolant line across the plating. The next hit meets a cold wall. |
| **Discharge** | Electric | Heal | Spell | 0 | 100% | 0% | 4 | Cleanse | 40 | 3.2s | Dump the whole charge at once. Everything riding on it goes with it. |
| **Earthing Roll** | Electric | Roll | Melee | 0 | 100% | 0% | 5 | — | 64 | 2.6s | Go to ground before it reaches you, and let the ground have it instead. |
| **Grave Jolt** | Electric | Strike | Ranged (volley) | 36 | 97% | 12% | 3 | Spark | 170 | 0.71s | A precise electrical jab. |
| **Jet Boot** | Electric | Lunge | Melee | 30 | 92% | 10% | 1 | Spark | 64 | 0.64s | Engineer starter. Boots fire once, hard, and you are standing in their guard. |
| **Ley Beam** | Electric | Channel | Spell | 44 | 92% | 10% | 1 | Spark | 201 | 1.63s | Arcanist starter. A sustained electric beam. Each moment it holds, the damage climbs. |
| **Mana Flood** | Electric | Channel | Spell | 24 | 98% | 6% | 1 | Spark | 191 | 1.25s | Arcanist bonus. Spend mana freely: a rapid torrent of bolts for 2 seconds. |
| **Mana Veil** | Electric | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Arcanist starter. Wraps a shell of condensed mana around the body. |
| **Overcharge** | Electric | Heavy | Spell | 58 | 88% | 18% | 0 | Spark | 171 | 2.03s | Arcanist bonus. Build up charge and release it — the delayed hit lands twice as hard. |
| **Piston Punch** | Electric | Heavy | Melee | 68 | 84% | 14% | 0 | Spark | 54 | 2.22s | Engineer starter. A gauntlet with one job, done all at once. |
| **Pulse Mend** | Electric | Heal | Spell | 0 | 100% | 0% | 3 | Mend | 40 | 3.2s | Restart the heart of it. A shock given deliberately, for once. |
| **Spark Haste** | Electric | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Lightning in the witch's heels. |
| **Spark Jab** | Electric | Strike | Melee | 32 | 98% | 14% | 3 | Spark | 40 | 0.53s | A knuckle full of static. |
| **Spell Pulse** | Electric | Strike | Spell | 34 | 100% | 8% | 2 | Spark | 88 | 1.04s | Arcanist starter. A radial burst of arcane force — pushes nearby foes back. |
| **Static Draw** | Electric | Strike | Ranged (long) | 38 | 94% | 14% | 2 | Leech | 295 | 0.81s | Earths them through you. What they were holding, you are holding now. |
| **Static Needle** | Electric | Strike | Spell | 28 | 100% | 12% | 3 | Spark | 288 | 0.84s | Spellweaver starter. A fast needle of lightning. |
| **Storm Cleave** | Electric | Lunge | Melee | 66 | 84% | 14% | 1 | Spark | 165 | 0.96s | Close the gap in a bolt and cleave on arrival. The charge sparks everything near the landing. |
| **Storm Lattice** | Electric | Strike | Ranged (long) | 48 | 90% | 12% | 2 | Spark | 250 | 0.92s | A cage of lightning. It jumps. |
| **Storm Lattice** | Electric | Strike | Spell | 46 | 94% | 12% | 1 | Spark | 185 | 1.32s | A lattice of bolts that leaps across five foes. |
| **Storm Step** | Electric | Blink | Spell | 16 | 100% | 10% | 3 | Spark | 152 | 0.66s | Spellweaver starter. Step through the bolt to their side. |
| **Storm Wail** | Electric | Strike | Spell | 50 | 86% | 8% | 1 | Spark | 240 | 1.38s | The sky answers back. |
| **Storm Ward** | Electric | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Spellweaver starter. A cage of sparks around you. |
| **Thunder Glyph** | Electric | Channel | Spell | 62 | 86% | 10% | 0 | Spark | 174 | 2.11s | Draw a glyph and let it strike four times. |
| **Time Wisp** | Electric | Strike | Ranged (volley) | 0 | 100% | 0% | 3 | — | 175 | 0.31s | Winds the witch's verses forward: every cooldown 1.5 s shorter. |
| **Weaver Lash** | Electric | Strike | Spell | 46 | 92% | 14% | 1 | Spark | 279 | 1.32s | Spellweaver starter. A lash that jumps to one more foe. |
| **Wrench Swing** | Electric | Strike | Melee | 40 | 96% | 12% | 2 | Spark | 48 | 0.67s | Engineer signature. A heavy spanner with a live lead taped to it. Not to code. |
| **Ash Blink** | Fire | Blink | Spell | 14 | 100% | 8% | 3 | Burn | 185 | 0.63s | Channeler starter. Leave as ash and arrive as fire. |
| **Ash Counter** | Fire | Strike | Ranged (fast) | 28 | 94% | 14% | 2 | Burn | 185 | 0.7s | A cinder flicked back. Small, mean, unreliable. |
| **Ash Maul** | Fire | Heavy | Melee | 74 | 80% | 10% | 0 | Burn | 64 | 2.33s | A hammer packed with embers. It lands like a verdict. |
| **Ash Pulse** | Fire | Strike | Spell | 28 | 100% | 8% | 2 | Burn | 84 | 0.95s | Embermage starter. A ring of hot ash pulses outward. |
| **Ash Step** | Fire | Blink | Melee | 16 | 92% | 10% | 2 | Burn | 64 | 0.45s | Leave a coal where you were. |
| **Battle Rush** | Fire | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Adrenaline: faster feet and sharper crits. |
| **Blood Rush** | Fire | Lunge | Melee | 40 | 86% | 14% | 1 | Burn | 64 | 0.73s | Bloodrager starter. A screaming charge that sets them alight. |
| **Burn It Out** | Fire | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Hold the flame to it until there is nothing left to be wrong. Unpleasant and quick. |
| **Burning Edge** | Fire | Strike | Melee | 48 | 90% | 16% | 1 | Burn | 56 | 0.8s | Ronin starter. The edge stays hot. |
| **Carnage** | Fire | Strike | Melee | 44 | 88% | 14% | 1 | Burn | 60 | 0.77s | Three wide burning swings that chew through a crowd. |
| **Cinder Bite** | Fire | Strike | Melee | 55 | 85% | 18% | 0 | Burn | 58 | 0.93s | Close, cruel, and hot. |
| **Cinder Lane** | Fire | Strike | Spell | 36 | 94% | 8% | 1 | Burn | 173 | 1.17s | Channeler starter. A lane of coals between you and them. |
| **Cinder Tumble** | Fire | Roll | Melee | 8 | 100% | 4% | 3 | — | 64 | 2.6s | Roll through coals. Distance or a scorch. |
| **Cinder Ward** | Fire | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Embermage starter. A ward of smouldering ash that blunts the next blow. |
| **Coal Rush** | Fire | Lunge | Melee | 36 | 90% | 12% | 1 | Burn | 64 | 0.7s | Charge through the coals and leave a scorch. |
| **Crescent Moon** | Fire | Strike | Melee | 38 | 94% | 30% | 2 | Burn | 60 | 0.65s | A crescent arc of flame off the drawn blade. |
| **Draw Lunge** | Fire | Lunge | Melee | 34 | 92% | 22% | 2 | Burn | 64 | 0.61s | Ronin starter. Draw on the way in. |
| **Eightfold Cut** | Fire | Strike | Melee | 18 | 98% | 34% | 2 | Burn | 48 | 0.47s | Eight cuts in a single breath. |
| **Ember Blast** | Fire | Strike | Spell | 54 | 92% | 14% | 1 | Burn | 261 | 1.44s | Embermage signature. A concentrated fireball that ignites on impact and lingers. |
| **Ember Cleave** | Fire | Strike | Melee | 48 | 90% | 14% | 1 | Burn | 56 | 0.8s | A burning arc that licks the foes beside the target. |
| **Ember Heart** | Fire | Heal | Spell | 18 | 100% | 0% | 2 | Mend | 40 | 3.2s | A warm coal of mending for the witch. |
| **Ember Mend** | Fire | Heal | Spell | 28 | 100% | 0% | 2 | Mend | 40 | 3.2s | Embermage starter. Draw heat back inward. Painful, but it knits the flesh. |
| **Ember Ring** | Fire | Strike | Spell | 30 | 100% | 8% | 2 | Burn | 80 | 0.98s | You flare. Every foe close to you catches. |
| **Ember Spin** | Fire | Strike | Melee | 52 | 88% | 36% | 0 | Burn | 64 | 0.9s | Spin a burning path around the target. Complete the ring and ignite — guaranteed. |
| **Ember Tithe** | Fire | Strike | Melee | 44 | 92% | 10% | 1 | Leech | 36 | 0.77s | Takes the warmth out of them and puts it in you. Close work: you have to be near enough to feel it. |
| **Ember Trail** | Fire | Strike | Spell | 42 | 95% | 12% | 1 | Burn | 200 | 1.26s | Leaves a burning stitch. |
| **Fire Torrent** | Fire | Channel | Spell | 22 | 98% | 8% | 1 | Burn | 197 | 1.21s | Embermage bonus. A rapid torrent of fireballs sprays forward. |
| **Firestorm** | Fire | Channel | Spell | 40 | 90% | 8% | 0 | Burn | 120 | 1.69s | Meteors fall in waves around the target. |
| **First Wail** | Fire | Strike | Ranged (volley) | 30 | 100% | 6% | 2 | — | 240 | 0.72s | A thin cry that still burns. |
| **Flame Whip** | Fire | Strike | Spell | 38 | 94% | 10% | 1 | Burn | 196 | 1.2s | A whip of fire that cracks across three foes. |
| **Flash Step** | Fire | Blink | Spell | 14 | 100% | 10% | 3 | Burn | 192 | 0.63s | Embermage starter. Blink through the flames to a new spot, scorching the path. |
| **Fury Dash** | Fire | Dash | Melee | 14 | 100% | 10% | 3 | Burn | 40 | 1.6s | Bloodrager starter. Dash through and leave a scorch. |
| **Glass Grin** | Fire | Strike | Melee | 48 | 90% | 28% | 1 | Expose | 64 | 0.8s | A smiling cut that opens guard. |
| **Hearth Line** | Fire | Strike | Ranged (fast) | 34 | 96% | 8% | 1 | Burn | 222 | 0.85s | A straight road of coals. |
| **Heatwave** | Fire | Channel | Spell | 0 | 100% | 0% | 3 | — | 124 | 0.53s | Thicken the air until it shimmers. Everything standing in it burns, and ice cannot keep its shape. |
| **Held Flame** | Fire | Channel | Spell | 58 | 86% | 10% | 0 | Burn | 208 | 2.03s | Channeler starter. Hold it until the flame is too big to keep. |
| **Iaido Draw** | Fire | Strike | Melee | 58 | 94% | 32% | 3 | Burn | 64 | 0.76s | Ronin signature. Draw and cut before they blink. |
| **Inferno** | Fire | Channel | Spell | 76 | 86% | 10% | 0 | Burn | 150 | 2.37s | Channeler signature. Become the fire for a heartbeat. |
| **Kiln Breath** | Fire | Strike | Ranged (fast) | 50 | 88% | 10% | 1 | Burn | 206 | 1.03s | The kiln exhales. |
| **Kiln Ward** | Fire | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Channeler starter. The kiln door shuts on the next hit. |
| **Pain Well** | Fire | Heal | Spell | 22 | 100% | 0% | 2 | Mend | 40 | 3.2s | Bloodrager starter. Hurt becomes a little health. |
| **Pyre Lunge** | Fire | Lunge | Melee | 30 | 86% | 14% | 1 | Burn | 64 | 0.64s | A burning step that only chips. |
| **Pyroclasm** | Fire | Heavy | Spell | 76 | 80% | 20% | 0 | Burn | 154 | 2.37s | Embermage bonus. A volcanic detonation. Sets everything in range alight. |
| **Rage Cleave** | Fire | Strike | Melee | 50 | 88% | 12% | 1 | Burn | 60 | 0.82s | Bloodrager starter. A wide burning cut. Neighbours catch it too. |
| **Rampage** | Fire | Heavy | Melee | 82 | 80% | 14% | 0 | Burn | 60 | 2.48s | Bloodrager signature. An unhinged overhead that sets them alight. |
| **Scorch Beam** | Fire | Channel | Spell | 38 | 94% | 10% | 1 | Burn | 206 | 1.52s | Embermage starter. A sustained fire beam — each second adds another burn stack. |
| **Second Draw** | Fire | Strike | Melee | 36 | 96% | 28% | 3 | Burn | 52 | 0.57s | Ronin starter. The cut after the draw. Still early. |
| **Sheath Dash** | Fire | Dash | Melee | 8 | 100% | 14% | 3 | — | 40 | 1.6s | Ronin starter. Sheathe and leave. |
| **Skullsplitter** | Fire | Heavy | Melee | 88 | 78% | 18% | 0 | Expose | 60 | 2.6s | Raise the axe high and bring it down through the guard. |
| **Solar Guillotine** | Fire | Heavy | Melee | 70 | 76% | 18% | 0 | Burn | 52 | 2.26s | One bright cut. The windup is honest. |
| **Starfall** | Fire | Channel | Spell | 64 | 84% | 10% | 0 | Burn | 175 | 2.14s | Pull a burning star down on them. Everything close burns too. |
| **War Chant** | Fire | Strike | Ranged (fast) | 0 | 100% | 0% | 2 | — | 190 | 0.39s | A battle hymn: 15% more damage and sharper crits for six seconds. |
| **Backbite** | Ghoul | Blink | Melee | 18 | 96% | 18% | 2 | Leech | 64 | 0.47s | A sip from the spine. Not a feast. |
| **Bat Swarm** | Ghoul | Blink | Melee | 18 | 96% | 12% | 3 | Leech | 64 | 0.41s | Burst into bats and reform beside them. |
| **Bat Swarm** | Ghoul | Strike | Spell | 22 | 100% | 8% | 1 | Leech | 290 | 0.96s | A swarm that bites five times and returns the blood. |
| **Blood Blink** | Ghoul | Blink | Spell | 18 | 94% | 14% | 3 | Leech | 183 | 0.69s | Nightlord starter. Blink on a vein and arrive fed. |
| **Blood Bound** | Ghoul | Lunge | Melee | 28 | 96% | 12% | 2 | Leech | 120 | 0.56s | The hunger carries you through three targets. Each sip is its own drink. |
| **Blood Step** | Ghoul | Blink | Melee | 20 | 92% | 14% | 2 | Leech | 64 | 0.49s | Step through them and keep a drop. |
| **Bone Ward** | Ghoul | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Dreadknight starter. Ribs lock across the next hit. |
| **Carrion Rend** | Ghoul | Strike | Melee | 40 | 94% | 20% | 2 | Leech | 48 | 0.67s | Claws that remember the last meal. |
| **Claw Sweep** | Ghoul | Heavy | Melee | 66 | 84% | 12% | 0 | Leech | 56 | 2.18s | Nightlord starter. A wide opening of the ribs. Neighbours get the spray. |
| **Crimson Drain** | Ghoul | Strike | Spell | 48 | 94% | 10% | 1 | Leech | 170 | 1.35s | Nightlord signature. Pull their blood across the air. |
| **Crypt Ward** | Ghoul | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Gravemage starter. A shield woven from the boundary between living and dead. |
| **Curse Cascade** | Ghoul | Channel | Spell | 22 | 96% | 8% | 1 | Gloom | 155 | 1.21s | Gravemage bonus. Curses cascade — each hit jumps to a new target. |
| **Death Knell** | Ghoul | Strike | Melee | 50 | 90% | 10% | 1 | Leech | 58 | 0.82s | The greatsword rings twice and the dead answer. |
| **Death Pulse** | Ghoul | Strike | Spell | 36 | 92% | 10% | 1 | Gloom | 88 | 1.17s | Gravemage starter. A pulse of death energy radiates outward. |
| **Death Storm** | Ghoul | Heavy | Spell | 62 | 84% | 18% | 0 | Gloom | 197 | 2.11s | Gravemage bonus. A storm of death magic crashes down on every foe nearby. |
| **Deep Thirst** | Ghoul | Channel | Spell | 62 | 84% | 10% | 0 | Leech | 114 | 2.11s | Nightlord starter. Hold the thirst until it is a river. |
| **Double Rake** | Ghoul | Strike | Melee | 36 | 98% | 12% | 2 | Leech | 44 | 0.63s | Two drags of the claws. The second follows a heartbeat later. |
| **Drink** | Ghoul | Strike | Spell | 42 | 92% | 12% | 1 | Leech | 181 | 1.26s | Nightlord starter. A short drink across the air. |
| **Fang Rend** | Ghoul | Strike | Melee | 44 | 94% | 14% | 1 | Leech | 46 | 0.77s | Nightlord starter. Teeth first, questions later. What it takes, you keep. |
| **Ghost Pact** | Ghoul | Strike | Ranged (fast) | 0 | 100% | 0% | 2 | — | 196 | 0.39s | For six seconds the witch's hits drink a tenth of what they deal. |
| **Ghoul Gift** | Ghoul | Heal | Spell | 16 | 100% | 0% | 1 | Mend | 40 | 3.2s | A sip of stolen life, offered back. |
| **Ghoul Maw** | Ghoul | Strike | Melee | 48 | 90% | 16% | 1 | Leech | 44 | 0.8s | Teeth first, manners never. |
| **Grave Curse** | Ghoul | Strike | Spell | 48 | 90% | 12% | 1 | Gloom | 264 | 1.35s | Gravemage signature. A death curse that eats health over ten seconds. |
| **Grave Grasp** | Ghoul | Strike | Spell | 46 | 92% | 12% | 1 | Root | 191 | 1.32s | Cold hands close on their ankles and hold. |
| **Grave Lurch** | Ghoul | Dash | Melee | 0 | 100% | 0% | 5 | — | 40 | 1.6s | Not running. Closer to falling forward, repeatedly, in the right direction. |
| **Grave Mend** | Ghoul | Heal | Spell | 32 | 100% | 0% | 2 | Mend | 40 | 3.2s | Gravemage starter. Drain a little life from the dark between worlds. |
| **Grave Pounce** | Ghoul | Lunge | Melee | 22 | 88% | 16% | 2 | Leech | 64 | 0.51s | In, bite, out. The bite is a sip. |
| **Grave Surge** | Ghoul | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Dreadknight starter. The hunger hurries the body. |
| **Hemorrhage** | Ghoul | Channel | Spell | 58 | 88% | 10% | 0 | Leech | 88 | 2.03s | Open every vein close by. |
| **Hunger Step** | Ghoul | Lunge | Melee | 28 | 92% | 14% | 2 | Leech | 64 | 0.56s | Dreadknight starter. Step in and take a mouthful. |
| **Marrow Cleave** | Ghoul | Heavy | Melee | 72 | 84% | 12% | 0 | Leech | 62 | 2.29s | A slow cleave that drinks from everyone it touches. |
| **Marrow Comet** | Ghoul | Channel | Spell | 62 | 82% | 14% | 0 | Leech | 183 | 2.11s | A rib torn into a comet. |
| **Mist Lunge** | Ghoul | Lunge | Melee | 32 | 90% | 18% | 2 | Leech | 64 | 0.6s | Nightlord starter. Go to mist, arrive as a mouth. |
| **Plate Bite** | Ghoul | Strike | Melee | 42 | 92% | 12% | 1 | Leech | 48 | 0.75s | Dreadknight starter. The plate bites, and you drink. |
| **Play Dead** | Ghoul | Roll | Melee | 0 | 100% | 0% | 5 | — | 64 | 2.6s | Drop. Be uninteresting. It works more often than it has any right to. |
| **Purge** | Ghoul | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Bring it up, be rid of it, carry on. The ghoul way is not a dignified one. |
| **Shadow Step** | Ghoul | Blink | Spell | 14 | 100% | 8% | 3 | Gloom | 131 | 0.63s | Gravemage starter. Step through the grave-dark to a new spot. |
| **Soul Reap** | Ghoul | Heavy | Melee | 70 | 86% | 10% | 0 | Leech | 60 | 2.26s | Dreadknight signature. A scything blow that drinks deep. |
| **Vein Ward** | Ghoul | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Nightlord starter. Their blood, worn as a ward. |
| **Avalanche** | Ice | Lunge | Melee | 34 | 90% | 10% | 1 | Root | 64 | 0.68s | Crash forward like falling snow, three heavy blows. |
| **Blizzard** | Ice | Channel | Spell | 28 | 96% | 10% | 1 | — | 198 | 1.33s | Frostweaver bonus. A sustained blizzard bombards the area with ice. |
| **Blizzard Needle** | Ice | Strike | Spell | 34 | 96% | 12% | 1 | — | 274 | 1.14s | Frostweaver starter. A volley of ice needles fired in a cone. |
| **Frost Bite** | Ice | Strike | Ranged (volley) | 44 | 92% | 12% | 1 | Sleep | 135 | 0.96s | Cold enough to dream. |
| **Frost Glide** | Ice | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Skate on your own ice for four seconds. |
| **Frost Mail** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | A coat of rime on the witch. |
| **Frost Mend** | Ice | Heal | Spell | 30 | 100% | 0% | 2 | Mend | 40 | 3.2s | Frostweaver starter. Draw the cold inward, numbing the pain and sealing wounds. |
| **Frost Obelisk** | Ice | Heavy | Melee | 68 | 82% | 12% | 0 | Root | 36 | 2.22s | An obelisk of ice spears up and freezes their feet. |
| **Frost Skate** | Ice | Roll | Melee | 6 | 100% | 8% | 3 | — | 64 | 2.6s | Skate the length of the blow. |
| **Frost Tithe** | Ice | Strike | Ranged (long) | 40 | 93% | 8% | 1 | Leech | 311 | 0.91s | Cold does not take heat so much as borrow it. It gives none of it back to them. |
| **Frost Weave** | Ice | Strike | Spell | 46 | 94% | 14% | 1 | — | 273 | 1.32s | Frostweaver signature. Threads of ice that wrap around foes and slow them. |
| **Glacial Burst** | Ice | Heavy | Spell | 72 | 82% | 20% | 0 | — | 167 | 2.29s | Frostweaver bonus. A glacial spike erupts, shattering into shards on impact. |
| **Glacier Charge** | Ice | Lunge | Melee | 40 | 92% | 14% | 1 | Root | 64 | 0.73s | Vanguard signature. Charge in and freeze their feet. |
| **Glacier Step** | Ice | Dash | Melee | 0 | 100% | 0% | 5 | — | 40 | 1.6s | Put ice under your feet and stop steering. You arrive whether you meant to or not. |
| **Glass Parry** | Ice | Strike | Ranged (fast) | 22 | 100% | 20% | 3 | Expose | 173 | 0.55s | A cold answer. Fail and the glass is yours. |
| **Grave Chill** | Ice | Strike | Ranged (fast) | 0 | 100% | 0% | 2 | — | 179 | 0.39s | A cold that clings: every foe around the witch is Soaked for four seconds. |
| **Hail Barrage** | Ice | Strike | Ranged (fast) | 40 | 90% | 8% | 1 | Sleep | 203 | 0.91s | Hail pours onto them and everything beside them. |
| **Ice Blink** | Ice | Blink | Spell | 12 | 100% | 8% | 3 | — | 213 | 0.6s | Frostweaver starter. Crystallise and reform at a new point. |
| **Ice Breath** | Ice | Heal | Spell | 24 | 100% | 0% | 2 | Mend | 40 | 3.2s | Vanguard starter. Cold air knits what the line broke. |
| **Ice Crown** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Three seconds of glass. |
| **Ice Shard** | Ice | Strike | Ranged (long) | 36 | 100% | 16% | 2 | — | 308 | 0.79s | A clean frozen needle. |
| **Ice Ward** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Frostweaver starter. A shell of ice plate that absorbs the next blow. |
| **Icicle Thrust** | Ice | Strike | Melee | 36 | 96% | 24% | 2 | Sleep | 64 | 0.63s | A long thin stab. Cold enough to dream. |
| **Long Winter** | Ice | Strike | Melee | 40 | 94% | 10% | 1 | Root | 56 | 0.73s | Vanguard starter. A patient cut that freezes the feet. |
| **Mirror Ward** | Ice | Ward | Spell | 8 | 100% | 6% | 3 | Shell | 70 | 5.5s | A pane that answers with a shard. |
| **Numb It** | Ice | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Cold enough and it stops mattering. Not a cure so much as a refusal. |
| **Permafrost** | Ice | Strike | Melee | 48 | 92% | 8% | 1 | Root | 56 | 0.8s | Plant the blade; ice spikes burst in a ring. |
| **Rime Edge** | Ice | Strike | Melee | 40 | 96% | 20% | 2 | Expose | 60 | 0.67s | A frosted edge that opens the guard. |
| **Rime Guard** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Vanguard starter. Rime plates the next wound shut. |
| **Rime Spire** | Ice | Strike | Ranged (fast) | 52 | 84% | 16% | 1 | Root | 191 | 1.05s | A spire from under their heel. |
| **Skate** | Ice | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Vanguard starter. Skate on your own frost for a few seconds. |
| **White Procession** | Ice | Strike | Ranged (volley) | 44 | 94% | 10% | 1 | Sleep | 137 | 0.96s | Saints of frost walk through the lane. |
| **Whiteout** | Ice | Strike | Spell | 48 | 90% | 8% | 0 | Silence | 189 | 1.46s | Steals the next word. |
| **Absolution** | Light | Heal | Spell | 40 | 100% | 0% | 2 | Mend | 40 | 3.2s | Absolver signature. A full prayer of mending. |
| **Answer** | Light | Strike | Melee | 40 | 94% | 14% | 2 | Expose | 56 | 0.67s | Oathkeeper starter. The answer to being hit. |
| **Ascent** | Light | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Seraph starter. Climb. The ground stops mattering. |
| **Censer Swing** | Light | Strike | Melee | 34 | 96% | 10% | 1 | Expose | 64 | 0.68s | Swing the chapel censer. Every foe in reach is blessed and blinded. |
| **Chapel Hymn** | Light | Channel | Spell | 66 | 90% | 8% | 0 | Expose | 196 | 2.18s | A cast. Other verses wait. |
| **Chapel Wheel** | Light | Strike | Ranged (long) | 40 | 92% | 12% | 1 | Expose | 284 | 0.91s | A wheel of saints. Pretty, and unkind. |
| **Choir Bell** | Light | Channel | Spell | 58 | 88% | 10% | 1 | Expose | 167 | 1.89s | A bell that staggers the ring. |
| **Court Step** | Light | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Sovereign starter. The court makes way. |
| **Crown Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Sovereign starter. The crown takes the blow. |
| **Crownfall** | Light | Strike | Spell | 52 | 90% | 10% | 0 | Silence | 258 | 1.52s | A golden crown falls from the sky and shatters. |
| **Crusade** | Light | Lunge | Melee | 36 | 92% | 12% | 1 | Expose | 64 | 0.7s | Charge, strike, strike again, then raise the shield. |
| **Dawn Blink** | Light | Blink | Spell | 12 | 100% | 10% | 3 | Expose | 157 | 0.6s | Beacon starter. Blink on a ray and leave them lit. |
| **Dawn Lance** | Light | Strike | Spell | 40 | 100% | 10% | 2 | — | 284 | 1.13s | Focused and unkind to void. |
| **Dawn Step** | Light | Blink | Spell | 14 | 100% | 8% | 3 | Expose | 182 | 0.63s | Radiant starter. Phase through a ray of light to reposition. |
| **Dawnblade** | Light | Strike | Melee | 46 | 94% | 14% | 2 | Expose | 64 | 0.72s | A blade of first light. |
| **Daybreak** | Light | Strike | Spell | 46 | 92% | 14% | 1 | Expose | 96 | 1.32s | The sun rises in a ring around you, twice. |
| **Divebomb** | Light | Lunge | Melee | 50 | 90% | 16% | 1 | Expose | 64 | 0.82s | Climb, then dive wings-first into the crowd. |
| **Divine Smite** | Light | Heavy | Melee | 70 | 86% | 14% | 0 | Expose | 58 | 2.26s | A pillar of light follows the blade down. |
| **Duck the Light** | Light | Roll | Melee | 0 | 100% | 0% | 5 | — | 64 | 2.6s | Everything is lit, including you. Get under it. |
| **Edict** | Light | Strike | Spell | 36 | 96% | 8% | 2 | Silence | 249 | 1.07s | Sovereign starter. A shorter decree. Still rude. |
| **Feather Cut** | Light | Strike | Spell | 32 | 96% | 14% | 2 | Expose | 197 | 1.01s | Seraph starter. A cut from above. |
| **Feather Glide** | Light | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Spread the wings and glide. |
| **Feather Storm** | Light | Strike | Spell | 24 | 98% | 14% | 1 | Expose | 248 | 0.99s | A storm of razor feathers falling around the target. |
| **Focus Lance** | Light | Strike | Ranged (volley) | 36 | 100% | 22% | 3 | Expose | 155 | 0.71s | A fast lance. It can speak before theirs. |
| **Forgiven** | Light | Strike | Spell | 24 | 100% | 6% | 2 | Expose | 274 | 0.89s | Absolver starter. A soft blow that still opens the guard. |
| **Full Grace** | Light | Heal | Spell | 46 | 100% | 0% | 2 | Mend | 40 | 3.2s | Absolver starter. The long prayer, said shorter. |
| **Glide Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Seraph starter. Feathers take the blow. |
| **Hallowed Step** | Light | Dash | Melee | 10 | 100% | 6% | 3 | — | 40 | 1.6s | A step of light. Untouchable for a heartbeat. |
| **Halo Mend** | Light | Heal | Spell | 22 | 100% | 4% | 2 | Mend | 40 | 3.2s | Mends the caster. |
| **Holy Flash** | Light | Strike | Spell | 46 | 90% | 14% | 2 | Expose | 230 | 1.22s | A lance of chapel-light. |
| **Judgment** | Light | Heavy | Melee | 80 | 84% | 12% | 0 | Expose | 64 | 2.45s | Oathkeeper signature. A sentence carried out in steel. |
| **Judgment Bell** | Light | Strike | Spell | 34 | 98% | 8% | 1 | Silence | 92 | 1.14s | A bell rings out over everyone close and silences them. |
| **Lantern Guard** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | A lantern ward around the witch. |
| **Lantern Rain** | Light | Strike | Ranged (volley) | 36 | 100% | 8% | 1 | Expose | 153 | 0.87s | Votives fall in a line. |
| **Lantern Vault** | Light | Blink | Melee | 14 | 100% | 8% | 3 | — | 64 | 0.37s | Leap the blow and tap them with the lantern. |
| **Lantern Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Beacon starter. The lantern takes the blow. |
| **Last Light** | Light | Strike | Ranged (volley) | 0 | 100% | 0% | 3 | — | 135 | 0.31s | For twenty seconds, a killing blow leaves the witch standing at a quarter health instead. Once. |
| **Levy** | Light | Strike | Spell | 44 | 90% | 10% | 1 | Expose | 166 | 1.29s | Sovereign starter. The crown collects, in light. |
| **Light Mend** | Light | Heal | Spell | 36 | 100% | 0% | 2 | Mend | 40 | 3.2s | Radiant starter. The light heals cleanly. No side effects. |
| **Light Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Radiant starter. A ward of pure light that blinds the next attacker. |
| **Mercy Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Absolver starter. Mercy, worn like armor. |
| **Noon Lance** | Light | Strike | Spell | 48 | 90% | 20% | 1 | Expose | 189 | 1.35s | Beacon starter. Noon, shaped into a lance. |
| **Nova Lance** | Light | Heavy | Spell | 66 | 88% | 20% | 0 | Expose | 171 | 2.18s | Radiant bonus. A single lance of pure light that pierces every foe in a line. |
| **Oath Charge** | Light | Lunge | Melee | 34 | 90% | 12% | 1 | Expose | 64 | 0.68s | Oathkeeper starter. Charge because you said you would. |
| **Pilgrim Step** | Light | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Absolver starter. A pilgrim's step out of the swing. |
| **Prism Bloom** | Light | Strike | Spell | 38 | 98% | 16% | 2 | Expose | 209 | 1.1s | Shards of light unfold like petals and open their guard. |
| **Prism Ray** | Light | Strike | Spell | 40 | 96% | 18% | 1 | Expose | 230 | 1.23s | A ray that splits through a prism to four more foes. |
| **Radiant Burst** | Light | Strike | Spell | 52 | 100% | 16% | 1 | Expose | 268 | 1.41s | Radiant signature. A burst of pure light — never misses, always exposes. |
| **Regal Cleave** | Light | Heavy | Melee | 70 | 84% | 14% | 0 | Expose | 58 | 2.26s | Sovereign starter. One stroke, delivered as a sentence. |
| **Reveal Beam** | Light | Strike | Spell | 34 | 98% | 10% | 2 | Expose | 191 | 1.04s | Beacon starter. A beam that shows the gap. |
| **Royal Guard** | Light | Strike | Spell | 30 | 100% | 6% | 1 | Expose | 253 | 1.08s | Phantom guards strike every foe near the throne. |
| **Royal Procession** | Light | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Make way. Faster stride for four seconds. |
| **Sanctuary** | Light | Heal | Spell | 44 | 100% | 0% | 2 | Mend | 40 | 3.2s | A long mend that keeps knitting after the prayer. |
| **Scepter Blow** | Light | Strike | Melee | 40 | 94% | 12% | 1 | Expose | 50 | 0.73s | Sovereign starter. The scepter is not ceremonial. It has a weight to it. |
| **Sky Mend** | Light | Heal | Spell | 28 | 100% | 0% | 2 | Mend | 40 | 3.2s | Seraph starter. Mend on the wing. |
| **Smiting Rod** | Light | Heavy | Melee | 70 | 84% | 12% | 0 | Expose | 60 | 2.26s | A sentence carried out with a rod. |
| **Solar Beam** | Light | Channel | Spell | 42 | 100% | 12% | 1 | Expose | 196 | 1.59s | Radiant starter. A steady beam of light that exposes everything it touches. |
| **Sun Pillar** | Light | Channel | Spell | 60 | 90% | 12% | 0 | Expose | 154 | 2.07s | A column of noon bursts from the ground under them. |
| **Sunburst** | Light | Channel | Spell | 70 | 90% | 12% | 0 | Expose | 270 | 2.26s | Beacon signature. A noon that burns through shadow. |
| **Sunstorm** | Light | Channel | Spell | 28 | 100% | 10% | 1 | Expose | 159 | 1.33s | Radiant bonus. Call down a storm of light bolts — nothing on the field is spared. |
| **Sworn Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Oathkeeper starter. The oath stands in front of you. |
| **Three-Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | No incoming harm for three seconds. |
| **Tithe of Noon** | Light | Strike | Ranged (volley) | 42 | 95% | 10% | 1 | Leech | 152 | 0.94s | Light gives freely and takes the same way. What it draws out of them it carries straight back. |
| **Unhex** | Light | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Pull a hex off the witch. |
| **Vow** | Light | Heavy | Melee | 68 | 82% | 12% | 0 | Expose | 60 | 2.22s | Oathkeeper starter. The vow, spoken with steel. |
| **Wing Blade** | Light | Strike | Melee | 40 | 94% | 16% | 1 | Expose | 50 | 0.73s | Seraph starter. The leading edge of a wing, drawn across the throat on the way past. |
| **Wingburst** | Light | Blink | Melee | 30 | 96% | 14% | 3 | — | 64 | 0.51s | Seraph signature. Fly to them on a burst of feathers. |
| **Banner Ward** | Normal | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Warlord starter. The banner takes the hit. |
| **Bone Boomerang** | Normal | Strike | Ranged (fast) | 30 | 96% | 12% | 2 | Spark | 183 | 0.72s | A thrown rib that rattles back to your hand. |
| **Bone Brace** | Normal | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Eat the hit on purpose. No slip. No chip. |
| **Bone Club** | Normal | Strike | Melee | 36 | 96% | 8% | 2 | — | 44 | 0.63s | A thigh bone swung like it is owed money. |
| **Bone Rattle** | Normal | Strike | Melee | 40 | 95% | 10% | 1 | Spark | 64 | 0.73s | Knuckles on a lid. |
| **Breath Roll** | Normal | Roll | Melee | 8 | 100% | 8% | 3 | — | 64 | 2.6s | Ironpalm starter. Roll on the exhale. Rarely slips. |
| **Coffin Nail** | Normal | Strike | Melee | 28 | 100% | 22% | 3 | — | 36 | 0.5s | One quick jab with a rusted nail. Fast and mean. |
| **Command Strike** | Normal | Strike | Melee | 44 | 94% | 10% | 1 | Expose | 56 | 0.77s | Warlord starter. A blow that tells the line where to look. |
| **Commander's Arc** | Normal | Strike | Melee | 50 | 92% | 10% | 1 | Expose | 60 | 0.82s | A wide sweeping cut that tells the line to follow. |
| **Deal Dash** | Normal | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Coinmaster starter. Leave the table. Quickly. |
| **Dragon Combo** | Normal | Strike | Melee | 24 | 98% | 14% | 2 | — | 42 | 0.53s | Jab, jab, palm, knee, uppercut: a five-step string. |
| **Field Mend** | Normal | Heal | Spell | 26 | 100% | 0% | 2 | Mend | 40 | 3.2s | Warlord starter. A short mend between orders. |
| **Flowing Step** | Normal | Dash | Melee | 8 | 100% | 8% | 3 | — | 40 | 1.6s | Water-smooth footwork. Rarely slips. |
| **Gilded Toss** | Normal | Strike | Ranged (volley) | 38 | 98% | 20% | 2 | Expose | 160 | 0.81s | Coinmaster signature. A coin to the eye. Rude and effective. |
| **Gold Rush** | Normal | Dash | Melee | 32 | 100% | 10% | 3 | Expose | 40 | 1.6s | Dash through the crowd scattering sharp coins. |
| **Grapple Hook** | Normal | Lunge | Melee | 20 | 94% | 10% | 2 | — | 64 | 0.49s | Hook them and pull yourself in. |
| **Gravedigger's Swing** | Normal | Heavy | Melee | 68 | 82% | 8% | 0 | Expose | 60 | 2.22s | A spade through the guard. The windup is honest. |
| **Hundred Palm** | Normal | Strike | Melee | 52 | 96% | 14% | 2 | — | 36 | 0.77s | Ironpalm signature. A blur of open-hand strikes. |
| **Interest** | Normal | Strike | Ranged (volley) | 40 | 92% | 18% | 1 | — | 131 | 0.91s | Coinmaster starter. The debt comes due as a thrown coin. |
| **Iron Rush** | Normal | Lunge | Melee | 32 | 92% | 12% | 2 | — | 64 | 0.6s | Ironpalm starter. Close the step and the palms follow. |
| **Jackpot** | Normal | Strike | Ranged (fast) | 18 | 96% | 20% | 2 | — | 171 | 0.59s | Seven coins, fired so fast they sound like one. |
| **Line Charge** | Normal | Lunge | Melee | 36 | 88% | 10% | 1 | Expose | 64 | 0.7s | Warlord starter. The line charges with you. |
| **Marrow Drain** | Normal | Strike | Spell | 34 | 95% | 6% | 1 | Leech | 178 | 1.14s | Takes the warmth out of a rib. |
| **Measured Strike** | Normal | Strike | Melee | 30 | 100% | 5% | 2 | — | 44 | 0.58s | Clean tempo. Nothing wasted. |
| **Odds Mark** | Normal | Strike | Ranged (long) | 28 | 100% | 8% | 2 | Expose | 312 | 0.7s | Coinmaster starter. Mark them. The next coin lands worse. |
| **Ossuary Drum** | Normal | Heavy | Melee | 44 | 90% | 8% | 0 | Spark | 36 | 1.77s | The floor keeps time and then hits. |
| **Palm Check** | Normal | Strike | Melee | 26 | 100% | 10% | 3 | — | 40 | 0.48s | Ironpalm starter. A checking palm. It always arrives first. |
| **Purse Hook** | Normal | Lunge | Melee | 22 | 94% | 12% | 2 | — | 64 | 0.51s | Coinmaster starter. Hook in and collect. |
| **Quickstep** | Normal | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Dash where you are moving. Brief evasion. |
| **Rally Cry** | Normal | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Warlord signature. Hasten your step and sharpen your crits. |
| **Rib Rush** | Normal | Lunge | Melee | 34 | 90% | 14% | 2 | — | 64 | 0.61s | Shoulder in with the ribcage and nick them on the way. |
| **Royal Decree** | Normal | Channel | Spell | 56 | 92% | 10% | 1 | Silence | 290 | 1.86s | Sovereign signature. By order of the crown, be quiet. |
| **Salt Riposte** | Normal | Strike | Ranged (volley) | 24 | 100% | 16% | 3 | — | 174 | 0.58s | Catch the blade and return a chip. It slips often. |
| **Salt Roll** | Normal | Roll | Melee | 0 | 100% | 0% | 3 | — | 64 | 2.6s | Distance decides the blow. Spam and you trip. |
| **Shake It Off** | Normal | Heal | Spell | 0 | 100% | 0% | 4 | Cleanse | 40 | 3.2s | No element to it. You just decide you are done carrying it. |
| **Shockwave Palm** | Normal | Heavy | Melee | 60 | 88% | 10% | 0 | Expose | 48 | 2.07s | One palm so heavy the air behind them breaks. |
| **Sidestep** | Normal | Blink | Melee | 0 | 100% | 0% | 5 | — | 64 | 0.22s | No element, no trick. You were there and now you are not. |
| **Temple Bell** | Normal | Heavy | Melee | 64 | 82% | 10% | 0 | Expose | 48 | 2.14s | Ironpalm starter. One heavy palm to the temple. |
| **Tri Blitz** | Normal | Lunge | Melee | 34 | 96% | 14% | 2 | — | 120 | 0.61s | Shoot into three enemies in a row — one hit apiece, no stopping. |
| **Warpath** | Normal | Lunge | Melee | 44 | 90% | 10% | 1 | Expose | 64 | 0.77s | Lead the charge: a lunge, a cleave, a shoulder. |
| **Absolve** | Spirit | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | The dead have heard worse. They take it off you without comment. |
| **Bell Step** | Spirit | Blink | Spell | 12 | 100% | 8% | 3 | — | 239 | 0.6s | Spirit Caller starter. A bell, and you are somewhere else. |
| **Bewilder** | Spirit | Channel | Spell | 0 | 100% | 0% | 3 | — | 145 | 0.53s | Loosen the field's grip on what is where. Foes lose the thread entirely and swing at nothing. |
| **Binding Lunge** | Spirit | Lunge | Melee | 30 | 90% | 12% | 1 | Root | 64 | 0.64s | Hexbinder starter. Close the distance and knot them to the spot. |
| **Blood Pact** | Spirit | Channel | Spell | 60 | 88% | 12% | 0 | Leech | 190 | 2.07s | Hexbinder signature. A signed curse that pays you back. |
| **Choir Pull** | Spirit | Strike | Spell | 36 | 94% | 8% | 1 | Leech | 241 | 1.17s | Spirit Caller starter. The choir takes a sip and hands it back. |
| **Debt Ring** | Spirit | Strike | Spell | 26 | 100% | 8% | 1 | Gloom | 247 | 1.02s | Hexbinder starter. Everyone near you owes a little life. |
| **Echo Pulse** | Spirit | Strike | Spell | 26 | 98% | 8% | 1 | Expose | 222 | 1.02s | Veilsinger bonus. An echo of the last spell you cast, rebounding back. |
| **Fear Step** | Spirit | Blink | Spell | 14 | 100% | 8% | 3 | Gloom | 193 | 0.63s | Vigilant starter. Step out of sight and leave them afraid. |
| **Final Crescendo** | Spirit | Heavy | Spell | 64 | 86% | 18% | 0 | Expose | 160 | 2.14s | Veilsinger bonus. The final note — a wave that slams every foe on screen. |
| **Ghost Step** | Spirit | Blink | Spell | 10 | 100% | 6% | 3 | Expose | 248 | 0.57s | Veilsinger starter. Step along a veil-thread to a new spot. |
| **Grave Circle** | Spirit | Strike | Melee | 50 | 88% | 38% | 0 | Gloom | 64 | 0.88s | Walk a slow ring around them. An unbroken orbit seals the curse and crits. |
| **Grave Nova** | Spirit | Strike | Spell | 34 | 100% | 6% | 2 | Gloom | 90 | 1.04s | A ring of grave-chill rolls out and hits every foe around you. |
| **Grave Waltz** | Spirit | Lunge | Melee | 38 | 94% | 14% | 2 | Leech | 64 | 0.65s | Three steps, one sip. |
| **Grave Ward** | Spirit | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Spirit Caller starter. The dead stand between you and the blow. |
| **Grave Whisper** | Spirit | Strike | Ranged (long) | 30 | 100% | 6% | 3 | Gloom | 304 | 0.64s | A low chill. |
| **Harmony Strike** | Spirit | Strike | Spell | 36 | 96% | 10% | 1 | Expose | 174 | 1.17s | Veilsinger starter. Three ascending notes, each one louder than the last. |
| **Hex Blade** | Spirit | Strike | Melee | 42 | 94% | 14% | 1 | Leech | 46 | 0.75s | Hexbinder starter. The sigil is cut into them, not drawn in the air. |
| **Hex Chain** | Spirit | Strike | Spell | 36 | 94% | 10% | 1 | Leech | 168 | 1.17s | A cursed chain that binds four foes together. |
| **Hex Ward** | Spirit | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Hexbinder starter. The hex sits on the next blow instead. |
| **Keen Whisper** | Spirit | Surge | Melee | 0 | 100% | 0% | 2 | Expose | 40 | 8s | Sharpen the witch's next cuts. |
| **Lantern Haft** | Spirit | Strike | Melee | 36 | 96% | 10% | 2 | Gloom | 48 | 0.63s | Vigilant starter. The watch does not only hold the light up. Sometimes it swings it. |
| **Lantern Ring** | Spirit | Strike | Spell | 28 | 100% | 6% | 1 | Gloom | 255 | 1.05s | Vigilant starter. Fear rolls out in a ring. |
| **Night Bite** | Spirit | Strike | Melee | 52 | 86% | 18% | 1 | Leech | 52 | 0.84s | Teeth with a receipt. |
| **Night Watch** | Spirit | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Vigilant starter. The watch takes the hit. |
| **Pack Fear** | Spirit | Strike | Ranged (fast) | 18 | 100% | 4% | 2 | Gloom | 205 | 0.59s | The ring flinches. Little damage, long chill. |
| **Pact Carve** | Spirit | Heavy | Melee | 62 | 86% | 12% | 0 | Leech | 54 | 2.11s | Hexbinder starter. The whole clause, in one stroke. It costs them more than you. |
| **Pact Step** | Spirit | Blink | Spell | 16 | 96% | 12% | 3 | Leech | 199 | 0.66s | Hexbinder starter. Step through the pact and take a drop. |
| **Phantom Hands** | Spirit | Strike | Spell | 44 | 94% | 10% | 1 | Leech | 188 | 1.29s | The dead reach up through the floor and take a sip. |
| **Requiem** | Spirit | Strike | Spell | 40 | 96% | 8% | 1 | Gloom | 104 | 1.23s | The choir sings in a ring, then sings again. |
| **Ribbon Lunge** | Spirit | Lunge | Melee | 30 | 96% | 18% | 2 | Gloom | 64 | 0.58s | Lunge on a ribbon and keep moving. |
| **Sentinel Shot** | Spirit | Strike | Spell | 40 | 96% | 14% | 2 | Gloom | 187 | 1.13s | A watchfire bolt that jumps to two more foes. |
| **Shadow Creep** | Spirit | Strike | Spell | 42 | 94% | 12% | 1 | Gloom | 202 | 1.26s | Arrives before the body does. |
| **Signed Cut** | Spirit | Strike | Spell | 40 | 92% | 12% | 1 | Leech | 206 | 1.23s | Hexbinder starter. A cut with your name already on the blood. |
| **Silk Roll** | Spirit | Roll | Melee | 10 | 100% | 14% | 3 | Gloom | 64 | 2.6s | Bladedancer starter. Silk, then you are behind the swing. |
| **Sixfold Ring** | Spirit | Strike | Spell | 30 | 100% | 6% | 1 | Gloom | 275 | 1.08s | Spirit Caller starter. A ring of spirits hits everyone close. |
| **Soul Mend** | Spirit | Heal | Spell | 34 | 100% | 0% | 2 | Mend | 40 | 3.2s | Spirit Caller signature. Borrowed spirits knit your wounds. |
| **Soul Weave** | Spirit | Strike | Spell | 34 | 100% | 6% | 2 | Leech | 186 | 1.04s | Thread the dead between foes; every stitch drinks. |
| **Spin Lunge** | Spirit | Lunge | Melee | 32 | 92% | 18% | 2 | Gloom | 64 | 0.6s | Bladedancer starter. Spin in and keep spinning. |
| **Spirit Glide** | Spirit | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Drift like a ghost. Faster for four seconds. |
| **Spirit Mend** | Spirit | Heal | Spell | 36 | 100% | 0% | 2 | Mend | 40 | 3.2s | Knit the witch's wounds from the veil. |
| **Spirit Mend** | Spirit | Heal | Spell | 32 | 100% | 0% | 2 | Mend | 40 | 3.2s | Veilsinger starter. A soft spirit hymn that mends in time with the song. |
| **Spirit Step** | Spirit | Dash | Melee | 0 | 100% | 0% | 5 | — | 40 | 1.6s | Something that is already gone gives you a shove. You cover the ground quickly. |
| **Step Cut** | Spirit | Strike | Melee | 34 | 98% | 16% | 3 | — | 52 | 0.55s | Bladedancer starter. The cut is the step. |
| **Tempo** | Spirit | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Bladedancer starter. The tempo lifts. Verses come back hungry. |
| **Veil Bulwark** | Spirit | Strike | Ranged (fast) | 0 | 100% | 0% | 3 | — | 222 | 0.31s | The veil thickens: the witch takes a quarter less damage for six seconds. |
| **Veil Rend** | Spirit | Strike | Melee | 52 | 88% | 22% | 1 | Gloom | 56 | 0.84s | Tears the veil, and whoever stands behind it. |
| **Veil Song** | Spirit | Strike | Spell | 46 | 94% | 12% | 1 | Expose | 284 | 1.32s | Veilsinger signature. A resonant note that bounces between nearby foes. |
| **Veil Storm** | Spirit | Strike | Melee | 26 | 98% | 16% | 2 | Gloom | 50 | 0.54s | A spinning storm of silk and steel, six cuts around you. |
| **Veil Ward** | Spirit | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Veilsinger starter. A ward woven from the edge of the veil. |
| **Vigil Step** | Spirit | Lunge | Melee | 28 | 92% | 10% | 1 | Gloom | 64 | 0.62s | Vigilant starter. Step into the dark where it is thickest and plant the lantern there. |
| **Vigil Ward** | Spirit | Ward | Spell | 10 | 100% | 0% | 3 | Shell | 40 | 5.5s | Vigilant signature. Spirits stand guard for three seconds. |
| **Voodoo Doll** | Spirit | Strike | Spell | 24 | 100% | 8% | 1 | Gloom | 233 | 0.99s | Pins in the doll, one at a time. |
| **Warding Circle** | Spirit | Strike | Spell | 30 | 100% | 6% | 1 | Gloom | 290 | 1.08s | A circle of lanterns that frightens and then flares. |
| **Watch Mend** | Spirit | Heal | Spell | 30 | 100% | 0% | 2 | Mend | 40 | 3.2s | Vigilant starter. The watch mends its own. |
| **Whirling Veil** | Spirit | Strike | Melee | 46 | 94% | 16% | 2 | Gloom | 64 | 0.72s | Bladedancer signature. A spinning dance of silk and steel. |
| **Wisp Bloom** | Spirit | Strike | Ranged (fast) | 0 | 100% | 0% | 2 | — | 225 | 0.39s | Little lights settle on the witch and mend her over five seconds. |
| **Wraith Claw** | Spirit | Strike | Melee | 44 | 94% | 16% | 2 | Gloom | 52 | 0.7s | Cold fingers that arrive before the hand. |
| **Abyss Drain** | Void | Heal | Spell | 30 | 100% | 0% | 2 | Mend | 40 | 3.2s | Ruinmage starter. Drain the void into the body. Heals a chunk of health. |
| **Abyss Rift** | Void | Channel | Spell | 74 | 86% | 14% | 0 | Gloom | 230 | 2.33s | Phasewalker signature. Tear a hole and let it stare. |
| **Annihilate** | Void | Heavy | Spell | 88 | 78% | 22% | 0 | Expose | 153 | 2.6s | Ruinmage bonus. The biggest spell in any book. Needs a long wind-up. |
| **Chain Hex** | Void | Strike | Spell | 40 | 92% | 16% | 1 | Spark | 210 | 1.23s | Hexes leap once. |
| **Curse Drain** | Void | Channel | Spell | 20 | 96% | 8% | 1 | Gloom | 113 | 1.18s | Ruinmage bonus. A stream of cursed mana that gloom-stacks everything it touches. |
| **Dark Ward** | Void | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Ruinmage starter. A ward woven from the dark between stars. |
| **Eclipse Cut** | Void | Strike | Melee | 50 | 88% | 14% | 1 | Gloom | 44 | 0.82s | Put the light out and cut while nothing can see the stroke coming. |
| **Event Horizon** | Void | Channel | Spell | 44 | 90% | 12% | 0 | Gloom | 117 | 1.77s | A small black hole that chews everything near it. |
| **Feint** | Void | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Nightblade starter. Sell the feint. Feet and crits sharpen. |
| **Hex Carousel** | Void | Strike | Ranged (long) | 42 | 90% | 16% | 1 | Spark | 275 | 0.94s | Hexes ride a wheel and hop once. |
| **Hex Sigil** | Void | Channel | Spell | 56 | 88% | 14% | 0 | Silence | 164 | 1.99s | A circle of runes draws itself under them, then goes off. |
| **Hollow Cut** | Void | Strike | Melee | 42 | 94% | 18% | 1 | Gloom | 52 | 0.75s | A cut that leaves a quiet hole. |
| **Hollow Dirge** | Void | Strike | Spell | 54 | 84% | 18% | 0 | Sleep | 246 | 1.55s | The long note under the floor. |
| **Hollow Tithe** | Void | Strike | Ranged (volley) | 46 | 89% | 16% | 1 | Leech | 143 | 0.98s | The hole in it has to be filled with something, and it is not fussy whose. |
| **Mirror Rift** | Void | Blink | Spell | 30 | 96% | 18% | 3 | Gloom | 151 | 0.87s | Blink, leaving a rift that cuts on both ends. |
| **Nowhere** | Void | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Phasewalker starter. A step that does not quite happen here. |
| **Null Cleave** | Void | Heavy | Melee | 74 | 80% | 12% | 0 | Silence | 64 | 2.33s | A black cleaver that steals the next word from everyone near. |
| **Opening Cut** | Void | Strike | Melee | 44 | 94% | 18% | 2 | Expose | 52 | 0.7s | Nightblade starter. The first honest cut after the feint. |
| **Phase Cut** | Void | Blink | Spell | 22 | 96% | 16% | 3 | Gloom | 238 | 0.75s | Phasewalker starter. Arrive already cutting. |
| **Rift Slip** | Void | Blink | Spell | 14 | 100% | 8% | 3 | Expose | 218 | 0.63s | Ruinmage starter. Slip through a micro-rift to safety. |
| **Rift Ward** | Void | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Phasewalker starter. The hole swallows one hit. |
| **Ruin Strike** | Void | Heavy | Spell | 72 | 82% | 16% | 0 | Expose | 255 | 2.29s | Ruinmage signature. A single massive void detonation. Reload is slow. |
| **Shadow Dash** | Void | Dash | Melee | 12 | 100% | 12% | 3 | Gloom | 40 | 1.6s | Slip through the dark and leave dread behind. |
| **Shadow Strike** | Void | Blink | Melee | 34 | 96% | 30% | 3 | Expose | 64 | 0.55s | Nightblade signature. Blink behind them and open the guard. |
| **Soul Tether** | Void | Strike | Ranged (long) | 0 | 100% | 0% | 3 | — | 290 | 0.31s | The ghost shoulders a third of every blow the witch takes for six seconds. |
| **Summon Bell** | Void | Channel | Spell | 12 | 100% | 4% | 1 | — | 203 | 1.03s | A bell for things that should stay buried. |
| **The Stare** | Void | Strike | Spell | 44 | 90% | 12% | 1 | Gloom | 209 | 1.29s | Phasewalker starter. Let the rift look at them. |
| **Thousand Cuts** | Void | Strike | Melee | 22 | 98% | 30% | 2 | Expose | 44 | 0.51s | Five cuts so fast they land as one. |
| **Throat Nick** | Void | Strike | Melee | 30 | 98% | 34% | 3 | Expose | 40 | 0.51s | Nightblade starter. A small cut in the gap. It likes to crit. |
| **Umbra Lunge** | Void | Lunge | Melee | 38 | 90% | 14% | 1 | Gloom | 64 | 0.71s | Slip across the gap in shadow and cut. |
| **Umbral Step** | Void | Blink | Melee | 30 | 96% | 26% | 3 | Gloom | 64 | 0.51s | Step through their shadow and stab twice on arrival. |
| **Unmake** | Void | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Take the part of you it was holding on to out of the world for a moment. It does not come back with it. |
| **Veil Interrupt** | Void | Strike | Ranged (volley) | 22 | 100% | 8% | 4 | Silence | 168 | 0.47s | Cut their verse. Yours is small on purpose. |
| **Veil Step** | Void | Blink | Melee | 16 | 100% | 10% | 3 | — | 64 | 0.39s | A short blink and a nick. It slips if you spam it. |
| **Void Blackout** | Void | Channel | Spell | 0 | 100% | 0% | 3 | — | 204 | 0.53s | Take the light out of the air and let what is behind it feed. Everything under it is gloomed and gnawed at. |
| **Void Crack** | Void | Strike | Spell | 42 | 90% | 12% | 1 | Expose | 235 | 1.26s | Ruinmage starter. A crack in the veil that exposes every foe it touches. |
| **Void Hymn** | Void | Channel | Spell | 72 | 84% | 12% | 0 | Gloom | 135 | 2.29s | The long note. Your hands are busy. |
| **Void Lantern** | Void | Strike | Ranged (volley) | 33 | 100% | 6% | 2 | Gloom | 169 | 0.76s | A light that eats light. |
| **Void Prowl** | Void | Blink | Melee | 30 | 94% | 20% | 2 | Gloom | 130 | 0.58s | Blink between three foes and leave dread in each one. Full damage each time. |
| **Void Rebuke** | Void | Strike | Ranged (fast) | 20 | 100% | 12% | 3 | Gloom | 224 | 0.53s | Turn their note inside out. |
| **Void Roll** | Void | Roll | Melee | 10 | 100% | 12% | 3 | Gloom | 64 | 2.6s | Nightblade starter. Roll through them and leave a chill. |
| **Void Shelter** | Void | Ward | Spell | 0 | 100% | 0% | 2 | Shell | 40 | 5.5s | The dark leans over the witch. |
| **Widow Fan** | Void | Strike | Ranged (long) | 30 | 100% | 10% | 2 | Gloom | 332 | 0.72s | A fan of black silk. It touches twice in the eye. |
| **Widow Shroud** | Void | Strike | Spell | 38 | 94% | 12% | 1 | Gloom | 184 | 1.2s | Wraps the rhythm. |
| **Widow Tumble** | Void | Roll | Melee | 8 | 100% | 6% | 3 | Gloom | 64 | 2.6s | A black roll. Far enough and the hymn misses. |
| **Boarding Lunge** | Water | Lunge | Melee | 32 | 90% | 14% | 2 | Soak | 64 | 0.6s | Corsair starter. Board them. The deck is wherever you land. |
| **Brine Blessing** | Water | Heal | Spell | 22 | 100% | 0% | 2 | Mend | 40 | 3.2s | Salt water that closes a cut. |
| **Brine Cloak** | Water | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Salt on the shoulders. The next blow is smaller. |
| **Brine Lash** | Water | Strike | Melee | 52 | 86% | 14% | 0 | Soak | 58 | 0.9s | Salt that bites twice in memory. |
| **Brine Ward** | Water | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Wellspring starter. Salt on the skin. The next blow is smaller. |
| **Broadside** | Water | Strike | Ranged (long) | 40 | 88% | 12% | 0 | Soak | 273 | 0.99s | A pistol volley and a cutlass slash in one motion. |
| **Current Step** | Water | Blink | Spell | 12 | 100% | 6% | 3 | Soak | 196 | 0.6s | Tidewitch starter. Ride a current to a new position. |
| **Cutlass Flurry** | Water | Strike | Melee | 50 | 94% | 16% | 2 | Soak | 48 | 0.76s | Corsair signature. Three salted cuts. |
| **Deluge** | Water | Strike | Spell | 36 | 96% | 8% | 1 | Soak | 96 | 1.17s | Tidewitch starter. Open the floodgates — water fills a wide ring. |
| **Drip Hex** | Water | Strike | Ranged (fast) | 32 | 100% | 6% | 1 | Soak | 184 | 0.83s | Soaks the joints. |
| **Heartbreak** | Water | Heavy | Spell | 66 | 86% | 18% | 0 | Gloom | 80 | 2.18s | Everything she held in, all at once. |
| **Low Blow** | Water | Strike | Melee | 34 | 96% | 22% | 2 | Soak | 44 | 0.61s | Corsair starter. Below the belt. Salt in it. |
| **Maelstrom** | Water | Channel | Spell | 68 | 88% | 8% | 0 | Soak | 190 | 2.22s | Wellspring signature. A whirlpool that drowns their stride. |
| **Maelstrom Ring** | Water | Channel | Spell | 30 | 96% | 10% | 0 | Soak | 140 | 1.5s | Tidewitch bonus. A spiralling vortex pulls and hammers every foe in range. |
| **Monsoon** | Water | Channel | Spell | 22 | 98% | 8% | 1 | Soak | 190 | 1.21s | The sky cries with her: five falling waves. |
| **Pale Foam** | Water | Strike | Ranged (long) | 30 | 100% | 4% | 2 | — | 258 | 0.72s | Soft water, perfect tempo. |
| **Plunder** | Water | Strike | Melee | 46 | 90% | 14% | 1 | Soak | 52 | 0.78s | Corsair starter. Take the cut and the coin of blood. |
| **Puddle Step** | Water | Blink | Spell | 10 | 100% | 8% | 3 | Soak | 145 | 0.57s | Sink into a puddle and come up somewhere else. |
| **Rinse** | Water | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Water does not argue with what is on you. It simply carries it off. |
| **Riptide Slash** | Water | Strike | Melee | 30 | 96% | 18% | 2 | Soak | 50 | 0.58s | A cross slash, then a reverse. |
| **Rising Dirge** | Water | Strike | Spell | 44 | 92% | 10% | 1 | — | 274 | 1.29s | The hymn of the reach. |
| **Salt Cathedral** | Water | Heal | Spell | 18 | 100% | 0% | 2 | Mend | 40 | 3.2s | A chapel of brine knits you. |
| **Salt Gash** | Water | Strike | Melee | 42 | 94% | 18% | 1 | Soak | 52 | 0.75s | A salted cut that never quite closes. |
| **Salt Roll** | Water | Roll | Melee | 10 | 100% | 10% | 3 | Soak | 64 | 2.6s | Corsair starter. Roll under the swing, soaking as you go. |
| **Salt Ward** | Water | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Tidewitch starter. A ward of salt water that hardens the body. |
| **Sip Vein** | Water | Strike | Ranged (volley) | 36 | 95% | 8% | 1 | Leech | 165 | 0.87s | Drinks a little life back. |
| **Sob Wave** | Water | Strike | Spell | 30 | 100% | 6% | 1 | Soak | 90 | 1.08s | One sob, and a wave rolls out around her. |
| **Sorrow Mend** | Water | Heal | Spell | 36 | 100% | 0% | 2 | Mend | 40 | 3.2s | Crying it out. It helps. |
| **Spring Mend** | Water | Heal | Spell | 40 | 100% | 0% | 2 | Mend | 40 | 3.2s | Wellspring starter. The spring closes the cut. |
| **Spring Tide** | Water | Surge | Melee | 0 | 100% | 0% | 4 | — | 40 | 8s | The tide comes in behind you and you go with it. Everything is suddenly faster. |
| **Spring Well** | Water | Strike | Spell | 34 | 94% | 6% | 1 | Soak | 180 | 1.14s | Wellspring starter. A well opens under them and soaks the ring. |
| **Storm Break** | Water | Strike | Ranged (long) | 44 | 90% | 10% | 1 | Soak | 334 | 0.96s | Open with the rain and bring it down on one of them at the same time. The field turns on the backswing. |
| **Summon Rain** | Water | Channel | Spell | 0 | 100% | 0% | 3 | — | 151 | 0.53s | Call the weather down. Everything on the field is soaked while it lasts, you included — water runs strong in it and fire struggles to hold. |
| **Tear Lance** | Water | Strike | Spell | 48 | 94% | 12% | 1 | Soak | 189 | 1.35s | Crying Girl signature. A lance of tears that pierces three foes. |
| **Tidal Mend** | Water | Heal | Spell | 34 | 100% | 0% | 2 | Mend | 40 | 3.2s | Tidewitch starter. The tide pulls the hurt out. Heals a steady amount. |
| **Tide Court** | Water | Strike | Ranged (fast) | 46 | 92% | 8% | 1 | Soak | 228 | 0.98s | A court of waves sits on them. |
| **Tide Crash** | Water | Strike | Spell | 50 | 94% | 12% | 1 | Soak | 209 | 1.38s | Tidewitch signature. A crashing wave that rolls forward and soaks everything it crosses. |
| **Tide Crasher** | Water | Lunge | Melee | 68 | 82% | 10% | 1 | Soak | 155 | 0.98s | Ride a wave of water at the target and break over them like a shore. |
| **Tide Mend** | Water | Heal | Spell | 28 | 100% | 0% | 2 | Mend | 40 | 3.2s | Drink the fight back. |
| **Tide Rush** | Water | Dash | Melee | 16 | 100% | 6% | 3 | Soak | 40 | 1.6s | Surf forward on a wave. |
| **Tide Slip** | Water | Lunge | Melee | 12 | 100% | 6% | 3 | Soak | 64 | 0.35s | Slide under the swing. Salt on the way out. |
| **Tide Step** | Water | Dash | Melee | 10 | 100% | 6% | 3 | Soak | 40 | 1.6s | Wellspring starter. Step with the tide. |
| **Tidebreaker** | Water | Heavy | Melee | 66 | 84% | 10% | 0 | Soak | 64 | 2.18s | A club of wave-worn timber. The splash soaks the ring. |
| **Tsunami** | Water | Strike | Spell | 50 | 90% | 6% | 0 | Soak | 280 | 1.49s | A wall of water that rolls over everything in front of it. |
| **Undertow** | Water | Strike | Spell | 46 | 92% | 8% | 1 | Soak | 279 | 1.32s | A wave rolls out and drags at everyone it reaches. |
| **Undertow Surge** | Water | Heavy | Spell | 62 | 86% | 16% | 0 | Soak | 258 | 2.11s | Tidewitch bonus. A massive undertow pulls all nearby foes into the blast. |
| **Urn Shell** | Water | Ward | Spell | 18 | 100% | 0% | 2 | Shell | 40 | 5.5s | A wet ward. |
| **Weeping Blade** | Water | Strike | Melee | 26 | 98% | 16% | 2 | Soak | 52 | 0.54s | A blade of tears: three quick cuts, then she weeps again. |
| **Wellspring** | Water | Strike | Ranged (volley) | 0 | 100% | 0% | 2 | — | 156 | 0.39s | Pours mana and breath back into the witch. |
| **Whirlpool** | Water | Strike | Spell | 28 | 100% | 6% | 1 | Soak | 70 | 1.05s | A whirlpool that keeps pulling, hit after hit. |

## Verse ranks

The Loadout and Library show each verse's live power (or heal/ward amount) at its current rank, the rank multiplier, and what the next rank gives. Ranking up shows the new value.

- Ranks 1–5: ×1.15 per rank (rank 5 = ×1.6 total).
- Ranks past 5: diminishing, toward ×3 at rank 60 (the top rank).

## Under the hood

- Auto-battle (TurboHunt) picks verses every 0.3 s: heal if under 50% health → ward if under 75% with no shield → roll if under 48% and close → best attack in reach (scored by power, element advantage, form bonus, distance). See [Combat Overview](Combat-Overview).
- A verse can only be cast when it is equipped, off cooldown, something is in reach (except self-verses), you are not asleep, not silenced (unless priority-2 or a mend), and not locked into a heavy or channel.
- **Fatigue** accrues from chaining blinks, dashes, rolls and lunges. Each adds 0.45–0.75 fatigue; fatigue fades at 0.35/s. High fatigue raises the slip chance (up to 82%). See [Defense and Evasion](Defense-and-Evasion#slips-and-fatigue).
