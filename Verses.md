# Verses

**Verses** are your attacks, spells, heals and movement skills. There are 144 in the game.

## In short

- You start with your class's verses. Each level gives **3 skill points**: open **Verses** (**V**) to unlock more or rank up the ones you have.
- **Ranks** start at 1. Ranks 1–5 each add **+15%** to damage, heals and shields (rank 5 = ×1.6). Ranks past 5 keep stacking at **+8%** each. There is no rank cap you will hit in play.
- Equip up to **9** verses. Only equipped verses are used, by you and by auto-battle.
- Every verse has an **element**, a **tactic** (how it plays) and a **form** (melee, ranged or spell).

## Reading a verse

| Stat | Meaning |
| --- | --- |
| **Power** | Size of the hit (base damage 6 + 0.42 × power). Also lengthens the cooldown. |
| **Accuracy** | Chance to hit. |
| **Crit** | Base critical chance. |
| **Priority** | Speeds up the cooldown (0.08 s per point). Priority-2 verses can be cast while **silenced**. |
| **Effect** | Status left on the target. See [Status Effects](Status-Effects). |
| **Reach** | How far the verse reaches, in pixels (32 px = 1 tile). |
| **Base cooldown** | Seconds between casts with no Swift, Focus, Magic skill or Haste. See [Damage and Formulas](Damage-and-Formulas#cooldowns). |

### Forms

- **Melee**: short reach (44 px), ×1.35 damage, 20% shorter cooldown, adds your weapon, ignores armor.
- **Ranged**: long reach, adds your weapon, reduced by armor. Each ranged verse has a style:
  - **volley** fires 3 shots at 55% each;
  - **fast** is the plain style;
  - **long** adds +48 px of reach.
- **Spell**: long reach (at least 156 px), pure damage. Ignores the type chart, gear elements and armor. Scales with Magic skill (×1.45, +2.5% per level). Cooldown ×1.35, shortened by Magic and Focus.

### Tactics

| Tactic | Verses | What it does |
| --- | --- | --- |
| **Strike** | 61 | A normal attack. Melee, ranged or spell depending on the verse. |
| **Heavy** | 9 | A slow, big hit: you are locked in place for 0.62s, it deals 1.7× damage and its cooldown is 1.7× longer. |
| **Channel** | 13 | A charged spell: locked in place for 1.15s, then 1.25× damage. Cooldown 1.7× longer. Counts as magic. |
| **Lunge** | 7 | Dash in, hit at 0.72× and dash back. You are untouchable for 0.42s. Can slip (Snag). |
| **Blink** | 11 | Teleport behind the target and hit at 0.55×. Breaks roots and soak, clears incoming melee, 0.45s of evasion. Can slip (Snag: 0.24× hit, no teleport). With no target, blinks 84px the way you face. |
| **Dash** | 6 | Burst of movement in the direction you hold. 0.42s of evasion, clears incoming melee, clips the nearest foe for 0.6×. Cooldown at least 1.6s. Cannot be used while rooted. |
| **Roll** | 6 | Dodge roll. Covers you from a blow depending on how far you get (see Defense and Evasion). Clips a close target at 0.36×. Cooldown at least 2.6s. |
| **Ward** | 11 | 3 seconds where nothing hurts you, plus a shield of (12 + power) × rank bonus. Cooldown at least 5.5s. |
| **Heal** | 10 | Restore (18 + 0.45 × power) × rank bonus health. Cooldown at least 3.2s. The only way to heal in Hardcore. |
| **Surge** | 10 | 4 seconds of Swift (+45% move speed) and +6 crit (+12 for Rally Cry and Battle Rush); your element hits harder while it lasts. Cooldown at least 8s. |

## All verses

Sorted by element. Use Ctrl+F or the [Glossary](Glossary) to find one.

| Verse | Element | Tactic | Form | Power | Accuracy | Crit | Priority | Effect | Reach | Base cooldown | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Banshee Howl** | Air | Strike | Spell | 46 | 90% | 10% | 2 | Gloom | 252 | 1.22s | Fear in a clean note. |
| **Banshee Reel** | Air | Strike | Ranged (fast) | 40 | 96% | 12% | 3 | Gloom | 177 | 0.75s | A dancing cut that arrives early. |
| **Crow Hop** | Air | Blink | Melee | 14 | 100% | 12% | 3 | — | 212 | 0.37s | A bird-step. The nick is a feather. |
| **Cyclone** | Air | Strike | Ranged (long) | 50 | 94% | 14% | 2 | — | 180 | 0.95s | Outrider signature. A fast tearing wind. |
| **Dread Ballad** | Air | Channel | Spell | 54 | 92% | 8% | 1 | Gloom | 220 | 1.82s | Songweaver signature. A verse that unsettles the ring. |
| **Fleetfoot** | Air | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Run far faster for four seconds. |
| **Gale Dash** | Air | Dash | Melee | 14 | 100% | 10% | 3 | — | 40 | 1.6s | Ride the wind forward and nick anything you pass. |
| **Ghost Gust** | Air | Strike | Ranged (fast) | 38 | 96% | 14% | 3 | — | 260 | 0.73s | A fast cutting gust. |
| **Ghost Step** | Air | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | The witch moves like a haunt for a few seconds. |
| **Moon Hook** | Air | Strike | Ranged (fast) | 32 | 94% | 18% | 2 | — | 280 | 0.75s | A hooked cut that lifts them. |
| **Moon Hop** | Air | Blink | Melee | 24 | 98% | 18% | 3 | — | 250 | 0.46s | Moonhopper signature. A huge hop that lands on their head. |
| **Piercing Volley** | Air | Strike | Ranged (fast) | 46 | 94% | 14% | 1 | Expose | 330 | 0.98s | Pathfinder signature. Arrows that punch through armor. |
| **Pirouette** | Air | Roll | Melee | 10 | 100% | 10% | 3 | — | 96 | 2.6s | Spin out of the blow with a flick of steel. |
| **Reed Lunge** | Air | Lunge | Melee | 26 | 90% | 12% | 2 | — | 239 | 0.54s | Dash in, nick, spring back. It can snag. |
| **Briar Cathedral** | Earth | Heavy | Melee | 54 | 86% | 8% | 0 | Root | 60 | 1.95s | The garden stands up and grabs. |
| **Briar Roll** | Earth | Roll | Melee | 10 | 100% | 6% | 3 | — | 90 | 2.6s | A thorn nick on the way through. Not a kill. |
| **Coffin Thorn** | Earth | Strike | Melee | 46 | 90% | 10% | 1 | — | 36 | 0.78s | A thorn from the lid. |
| **Crypt Spore** | Earth | Strike | Ranged (fast) | 28 | 95% | 6% | 1 | Sleep | 182 | 0.78s | Dust that makes eyelids heavy. |
| **Grave Hammer** | Earth | Heavy | Melee | 78 | 78% | 8% | 0 | Root | 72 | 2.41s | A heavy windup. You cannot weave through it. |
| **Grave Quake** | Earth | Strike | Spell | 50 | 88% | 10% | 0 | Expose | 130 | 1.49s | The floor takes a side. |
| **Grave Root** | Earth | Strike | Ranged (long) | 34 | 100% | 4% | 0 | Root | 306 | 0.93s | Pins feet to the barrow. |
| **Root Ward** | Earth | Ward | Spell | 0 | 100% | 0% | 2 | Shell | 40 | 5.5s | Roots stand between the witch and the blow. |
| **Shield Bash** | Earth | Heavy | Melee | 58 | 92% | 6% | 1 | Root | 40 | 1.89s | Bulwark signature. A shield to the face roots them in place. |
| **Tectonic Slam** | Earth | Heavy | Melee | 86 | 78% | 8% | 0 | Root | 120 | 2.56s | Earthshaker signature. The ground breaks under them. |
| **Thorn Answer** | Earth | Strike | Ranged (long) | 26 | 96% | 10% | 2 | Root | 257 | 0.68s | Roots bite the striker if you do not slip. |
| **Widow Vine** | Earth | Strike | Spell | 50 | 88% | 12% | 0 | Root | 166 | 1.49s | Binds, then tightens. |
| **Arc Blink** | Electric | Blink | Melee | 18 | 100% | 10% | 3 | Spark | 247 | 0.41s | Ride a lightning arc to their side. |
| **Arc Bolt** | Electric | Channel | Spell | 64 | 90% | 12% | 0 | Spark | 210 | 2.14s | Spellweaver signature. A long-charged bolt that chains sparks. |
| **Grave Jolt** | Electric | Strike | Ranged (volley) | 36 | 97% | 12% | 3 | Spark | 170 | 0.71s | A precise electrical jab. |
| **Spark Haste** | Electric | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Lightning in the witch's heels. |
| **Storm Lattice** | Electric | Strike | Ranged (long) | 48 | 90% | 12% | 2 | Spark | 250 | 0.92s | A cage of lightning. It jumps. |
| **Storm Wail** | Electric | Strike | Spell | 50 | 86% | 8% | 1 | Spark | 240 | 1.38s | The sky answers back. |
| **Ash Counter** | Fire | Strike | Ranged (fast) | 28 | 94% | 14% | 2 | Burn | 185 | 0.7s | A cinder flicked back. Small, mean, unreliable. |
| **Ash Step** | Fire | Blink | Melee | 16 | 92% | 10% | 2 | Burn | 133 | 0.45s | Leave a coal where you were. |
| **Battle Rush** | Fire | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Adrenaline: faster feet and sharper crits. |
| **Cinder Bite** | Fire | Strike | Melee | 55 | 85% | 18% | 0 | Burn | 60 | 0.93s | Close, cruel, and hot. |
| **Cinder Tumble** | Fire | Roll | Melee | 8 | 100% | 4% | 3 | — | 88 | 2.6s | Roll through coals. Distance or a scorch. |
| **Ember Heart** | Fire | Heal | Spell | 18 | 100% | 0% | 2 | Mend | 40 | 3.2s | A warm coal of mending for the witch. |
| **Ember Trail** | Fire | Strike | Spell | 42 | 95% | 12% | 1 | Burn | 200 | 1.26s | Leaves a burning stitch. |
| **First Wail** | Fire | Strike | Ranged (volley) | 30 | 100% | 6% | 2 | — | 240 | 0.72s | A thin cry that still burns. |
| **Glass Grin** | Fire | Strike | Melee | 48 | 90% | 28% | 1 | Expose | 72 | 0.8s | A smiling cut that opens guard. |
| **Hearth Line** | Fire | Strike | Ranged (fast) | 34 | 96% | 8% | 1 | Burn | 222 | 0.85s | A straight road of coals. |
| **Iaido Draw** | Fire | Strike | Melee | 58 | 94% | 32% | 3 | Burn | 210 | 0.76s | Ronin signature. Draw and cut before they blink. |
| **Inferno** | Fire | Channel | Spell | 76 | 86% | 10% | 0 | Burn | 150 | 2.37s | Channeler signature. Become the fire for a heartbeat. |
| **Kiln Breath** | Fire | Strike | Ranged (fast) | 50 | 88% | 10% | 1 | Burn | 206 | 1.03s | The kiln exhales. |
| **Pyre Lunge** | Fire | Lunge | Melee | 30 | 86% | 14% | 1 | Burn | 166 | 0.64s | A burning step that only chips. |
| **Rampage** | Fire | Heavy | Melee | 82 | 80% | 14% | 0 | Burn | 60 | 2.48s | Bloodrager signature. An unhinged overhead that sets them alight. |
| **Solar Guillotine** | Fire | Heavy | Melee | 70 | 76% | 18% | 0 | Burn | 52 | 2.26s | One bright cut. The windup is honest. |
| **Backbite** | Ghoul | Blink | Melee | 18 | 96% | 18% | 2 | Leech | 190 | 0.47s | A sip from the spine. Not a feast. |
| **Bat Swarm** | Ghoul | Blink | Melee | 18 | 96% | 12% | 3 | Leech | 139 | 0.41s | Burst into bats and reform beside them. |
| **Blood Step** | Ghoul | Blink | Melee | 20 | 92% | 14% | 2 | Leech | 178 | 0.49s | Step through them and keep a drop. |
| **Crimson Drain** | Ghoul | Strike | Spell | 48 | 94% | 10% | 1 | Leech | 170 | 1.35s | Nightlord signature. Pull their blood across the air. |
| **Ghoul Gift** | Ghoul | Heal | Spell | 16 | 100% | 0% | 1 | Mend | 40 | 3.2s | A sip of stolen life, offered back. |
| **Grave Pounce** | Ghoul | Lunge | Melee | 22 | 88% | 16% | 2 | Leech | 140 | 0.51s | In, bite, out. The bite is a sip. |
| **Marrow Comet** | Ghoul | Channel | Spell | 62 | 82% | 14% | 0 | Leech | 183 | 2.11s | A rib torn into a comet. |
| **Soul Reap** | Ghoul | Heavy | Melee | 70 | 86% | 10% | 0 | Leech | 60 | 2.26s | Dreadknight signature. A scything blow that drinks deep. |
| **Frost Bite** | Ice | Strike | Ranged (volley) | 44 | 92% | 12% | 1 | Sleep | 135 | 0.96s | Cold enough to dream. |
| **Frost Glide** | Ice | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Skate on your own ice for four seconds. |
| **Frost Mail** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | A coat of rime on the witch. |
| **Frost Skate** | Ice | Roll | Melee | 6 | 100% | 8% | 3 | — | 110 | 2.6s | Skate the length of the blow. |
| **Glacier Charge** | Ice | Lunge | Melee | 40 | 92% | 14% | 1 | Root | 190 | 0.73s | Vanguard signature. Charge in and freeze their feet. |
| **Glass Parry** | Ice | Strike | Ranged (fast) | 22 | 100% | 20% | 3 | Expose | 173 | 0.55s | A cold answer. Fail and the glass is yours. |
| **Ice Crown** | Ice | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Three seconds of glass. |
| **Ice Shard** | Ice | Strike | Ranged (long) | 36 | 100% | 16% | 2 | — | 308 | 0.79s | A clean frozen needle. |
| **Mirror Ward** | Ice | Ward | Spell | 8 | 100% | 6% | 3 | Shell | 70 | 5.5s | A pane that answers with a shard. |
| **Rime Spire** | Ice | Strike | Ranged (fast) | 52 | 84% | 16% | 1 | Root | 191 | 1.05s | A spire from under their heel. |
| **White Procession** | Ice | Strike | Ranged (volley) | 44 | 94% | 10% | 1 | Sleep | 137 | 0.96s | Saints of frost walk through the lane. |
| **Whiteout** | Ice | Strike | Spell | 48 | 90% | 8% | 0 | Silence | 189 | 1.46s | Steals the next word. |
| **Absolution** | Light | Heal | Spell | 40 | 100% | 0% | 2 | Mend | 40 | 3.2s | Absolver signature. A full prayer of mending. |
| **Chapel Hymn** | Light | Channel | Spell | 66 | 90% | 8% | 0 | Expose | 196 | 2.18s | A cast. Other verses wait. |
| **Chapel Wheel** | Light | Strike | Ranged (long) | 40 | 92% | 12% | 1 | Expose | 284 | 0.91s | A wheel of saints. Pretty, and unkind. |
| **Choir Bell** | Light | Channel | Spell | 58 | 88% | 10% | 1 | Expose | 167 | 1.89s | A bell that staggers the ring. |
| **Dawn Lance** | Light | Strike | Spell | 40 | 100% | 10% | 2 | — | 284 | 1.13s | Focused and unkind to void. |
| **Feather Glide** | Light | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Spread the wings and glide. |
| **Focus Lance** | Light | Strike | Ranged (volley) | 36 | 100% | 22% | 3 | Expose | 155 | 0.71s | A fast lance. It can speak before theirs. |
| **Hallowed Step** | Light | Dash | Melee | 10 | 100% | 6% | 3 | — | 40 | 1.6s | A step of light. Untouchable for a heartbeat. |
| **Halo Mend** | Light | Heal | Spell | 22 | 100% | 4% | 2 | Mend | 40 | 3.2s | Mends the caster. |
| **Holy Flash** | Light | Strike | Spell | 46 | 90% | 14% | 2 | Expose | 230 | 1.22s | A lance of chapel-light. |
| **Judgment** | Light | Heavy | Melee | 80 | 84% | 12% | 0 | Expose | 64 | 2.45s | Oathkeeper signature. A sentence carried out in steel. |
| **Lantern Guard** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | A lantern ward around the witch. |
| **Lantern Rain** | Light | Strike | Ranged (volley) | 36 | 100% | 8% | 1 | Expose | 153 | 0.87s | Votives fall in a line. |
| **Lantern Vault** | Light | Blink | Melee | 14 | 100% | 8% | 3 | — | 195 | 0.37s | Leap the blow and tap them with the lantern. |
| **Royal Procession** | Light | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Make way. Faster stride for four seconds. |
| **Sunburst** | Light | Channel | Spell | 70 | 90% | 12% | 0 | Expose | 270 | 2.26s | Beacon signature. A noon that burns through shadow. |
| **Three-Ward** | Light | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | No incoming harm for three seconds. |
| **Unhex** | Light | Heal | Spell | 0 | 100% | 0% | 3 | Cleanse | 40 | 3.2s | Pull a hex off the witch. |
| **Wingburst** | Light | Blink | Melee | 30 | 96% | 14% | 3 | — | 220 | 0.51s | Seraph signature. Fly to them on a burst of feathers. |
| **Bone Brace** | Normal | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Eat the hit on purpose. No slip. No chip. |
| **Bone Rattle** | Normal | Strike | Melee | 40 | 95% | 10% | 1 | Spark | 72 | 0.73s | Knuckles on a lid. |
| **Flowing Step** | Normal | Dash | Melee | 8 | 100% | 8% | 3 | — | 40 | 1.6s | Water-smooth footwork. Rarely slips. |
| **Gilded Toss** | Normal | Strike | Ranged (volley) | 38 | 98% | 20% | 2 | Expose | 160 | 0.81s | Coinmaster signature. A coin to the eye. Rude and effective. |
| **Grapple Hook** | Normal | Lunge | Melee | 20 | 94% | 10% | 2 | — | 211 | 0.49s | Hook them and pull yourself in. |
| **Hundred Palm** | Normal | Strike | Melee | 52 | 96% | 14% | 2 | — | 36 | 0.77s | Ironpalm signature. A blur of open-hand strikes. |
| **Marrow Drain** | Normal | Strike | Spell | 34 | 95% | 6% | 1 | Leech | 178 | 1.14s | Takes the warmth out of a rib. |
| **Measured Strike** | Normal | Strike | Melee | 30 | 100% | 5% | 2 | — | 44 | 0.58s | Clean tempo. Nothing wasted. |
| **Ossuary Drum** | Normal | Heavy | Melee | 44 | 90% | 8% | 0 | Spark | 36 | 1.77s | The floor keeps time and then hits. |
| **Quickstep** | Normal | Dash | Melee | 0 | 100% | 0% | 3 | — | 40 | 1.6s | Dash where you are moving. Brief evasion. |
| **Rally Cry** | Normal | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Warlord signature. Hasten your step and sharpen your crits. |
| **Royal Decree** | Normal | Channel | Spell | 56 | 92% | 10% | 1 | Silence | 290 | 1.86s | Sovereign signature. By order of the crown, be quiet. |
| **Salt Riposte** | Normal | Strike | Ranged (volley) | 24 | 100% | 16% | 3 | — | 174 | 0.58s | Catch the blade and return a chip. It slips often. |
| **Salt Roll** | Normal | Roll | Melee | 0 | 100% | 0% | 3 | — | 80 | 2.6s | Distance decides the blow. Spam and you trip. |
| **Blood Pact** | Spirit | Channel | Spell | 60 | 88% | 12% | 0 | Leech | 190 | 2.07s | Hexbinder signature. A signed curse that pays you back. |
| **Grave Waltz** | Spirit | Lunge | Melee | 38 | 94% | 14% | 2 | Leech | 165 | 0.65s | Three steps, one sip. |
| **Grave Whisper** | Spirit | Strike | Ranged (long) | 30 | 100% | 6% | 3 | Gloom | 304 | 0.64s | A low chill. |
| **Keen Whisper** | Spirit | Surge | Melee | 0 | 100% | 0% | 2 | Expose | 40 | 8s | Sharpen the witch's next cuts. |
| **Night Bite** | Spirit | Strike | Melee | 52 | 86% | 18% | 1 | Leech | 52 | 0.84s | Teeth with a receipt. |
| **Pack Fear** | Spirit | Strike | Ranged (fast) | 18 | 100% | 4% | 2 | Gloom | 205 | 0.59s | The ring flinches. Little damage, long chill. |
| **Shadow Creep** | Spirit | Strike | Spell | 42 | 94% | 12% | 1 | Gloom | 202 | 1.26s | Arrives before the body does. |
| **Soul Mend** | Spirit | Heal | Spell | 34 | 100% | 0% | 2 | Mend | 40 | 3.2s | Spirit Caller signature. Borrowed spirits knit your wounds. |
| **Spirit Glide** | Spirit | Surge | Melee | 0 | 100% | 0% | 3 | — | 40 | 8s | Drift like a ghost. Faster for four seconds. |
| **Spirit Mend** | Spirit | Heal | Spell | 36 | 100% | 0% | 2 | Mend | 40 | 3.2s | Knit the witch's wounds from the veil. |
| **Vigil Ward** | Spirit | Ward | Spell | 10 | 100% | 0% | 3 | Shell | 40 | 5.5s | Vigilant signature. Spirits stand guard for three seconds. |
| **Whirling Veil** | Spirit | Strike | Melee | 46 | 94% | 16% | 2 | Gloom | 90 | 0.72s | Bladedancer signature. A spinning dance of silk and steel. |
| **Abyss Rift** | Void | Channel | Spell | 74 | 86% | 14% | 0 | Gloom | 230 | 2.33s | Phasewalker signature. Tear a hole and let it stare. |
| **Chain Hex** | Void | Strike | Spell | 40 | 92% | 16% | 1 | Spark | 210 | 1.23s | Hexes leap once. |
| **Hex Carousel** | Void | Strike | Ranged (long) | 42 | 90% | 16% | 1 | Spark | 275 | 0.94s | Hexes ride a wheel and hop once. |
| **Hollow Dirge** | Void | Strike | Spell | 54 | 84% | 18% | 0 | Sleep | 246 | 1.55s | The long note under the floor. |
| **Shadow Dash** | Void | Dash | Melee | 12 | 100% | 12% | 3 | Gloom | 40 | 1.6s | Slip through the dark and leave dread behind. |
| **Shadow Strike** | Void | Blink | Melee | 34 | 96% | 30% | 3 | Expose | 200 | 0.55s | Nightblade signature. Blink behind them and open the guard. |
| **Summon Bell** | Void | Channel | Spell | 12 | 100% | 4% | 1 | — | 203 | 1.03s | A bell for things that should stay buried. |
| **Veil Interrupt** | Void | Strike | Ranged (volley) | 22 | 100% | 8% | 4 | Silence | 168 | 0.47s | Cut their verse. Yours is small on purpose. |
| **Veil Step** | Void | Blink | Melee | 16 | 100% | 10% | 3 | — | 241 | 0.39s | A short blink and a nick. It slips if you spam it. |
| **Void Hymn** | Void | Channel | Spell | 72 | 84% | 12% | 0 | Gloom | 135 | 2.29s | The long note. Your hands are busy. |
| **Void Lantern** | Void | Strike | Ranged (volley) | 33 | 100% | 6% | 2 | Gloom | 169 | 0.76s | A light that eats light. |
| **Void Rebuke** | Void | Strike | Ranged (fast) | 20 | 100% | 12% | 3 | Gloom | 224 | 0.53s | Turn their note inside out. |
| **Void Shelter** | Void | Ward | Spell | 0 | 100% | 0% | 2 | Shell | 40 | 5.5s | The dark leans over the witch. |
| **Widow Fan** | Void | Strike | Ranged (long) | 30 | 100% | 10% | 2 | Gloom | 332 | 0.72s | A fan of black silk. It touches twice in the eye. |
| **Widow Shroud** | Void | Strike | Spell | 38 | 94% | 12% | 1 | Gloom | 184 | 1.2s | Wraps the rhythm. |
| **Widow Tumble** | Void | Roll | Melee | 8 | 100% | 6% | 3 | Gloom | 96 | 2.6s | A black roll. Far enough and the hymn misses. |
| **Brine Blessing** | Water | Heal | Spell | 22 | 100% | 0% | 2 | Mend | 40 | 3.2s | Salt water that closes a cut. |
| **Brine Cloak** | Water | Ward | Spell | 0 | 100% | 0% | 3 | Shell | 40 | 5.5s | Salt on the shoulders. The next blow is smaller. |
| **Brine Lash** | Water | Strike | Melee | 52 | 86% | 14% | 0 | Soak | 60 | 0.9s | Salt that bites twice in memory. |
| **Cutlass Flurry** | Water | Strike | Melee | 50 | 94% | 16% | 2 | Soak | 48 | 0.76s | Corsair signature. Three salted cuts. |
| **Drip Hex** | Water | Strike | Ranged (fast) | 32 | 100% | 6% | 1 | Soak | 184 | 0.83s | Soaks the joints. |
| **Maelstrom** | Water | Channel | Spell | 68 | 88% | 8% | 0 | Soak | 190 | 2.22s | Wellspring signature. A whirlpool that drowns their stride. |
| **Pale Foam** | Water | Strike | Ranged (long) | 30 | 100% | 4% | 2 | — | 258 | 0.72s | Soft water, perfect tempo. |
| **Rising Dirge** | Water | Strike | Spell | 44 | 92% | 10% | 1 | — | 274 | 1.29s | The hymn of the reach. |
| **Salt Cathedral** | Water | Heal | Spell | 18 | 100% | 0% | 2 | Mend | 40 | 3.2s | A chapel of brine knits you. |
| **Sip Vein** | Water | Strike | Ranged (volley) | 36 | 95% | 8% | 1 | Leech | 165 | 0.87s | Drinks a little life back. |
| **Tide Court** | Water | Strike | Ranged (fast) | 46 | 92% | 8% | 1 | Soak | 228 | 0.98s | A court of waves sits on them. |
| **Tide Mend** | Water | Heal | Spell | 28 | 100% | 0% | 2 | Mend | 40 | 3.2s | Drink the fight back. |
| **Tide Rush** | Water | Dash | Melee | 16 | 100% | 6% | 3 | Soak | 40 | 1.6s | Surf forward on a wave. |
| **Tide Slip** | Water | Lunge | Melee | 12 | 100% | 6% | 3 | Soak | 128 | 0.35s | Slide under the swing. Salt on the way out. |
| **Urn Shell** | Water | Ward | Spell | 18 | 100% | 0% | 2 | Shell | 40 | 5.5s | A wet ward. |
