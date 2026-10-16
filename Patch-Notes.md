# Patch Notes

## V6.2 — UI Remake

Every screen except the Character Sheet was rebuilt on one shared kit (`src/components/ui-kit.tsx`).

- **HUD:** vitals top-left, target frame top-centre while fighting, foldable tracker top-right (day/night, survival, bounties, Bounty Stars, map quest, lobby), bottom dock with verse bar and all menu buttons.
- **Windows:** Skills & Perks, Verses, Quests, Map, Spirits, Crafting, Survival & Camp, Lobby, Menu, NPC talk, right-click menu and death screen all share one card/tab/meter/chip system.
- **Gear split:** Gear Inventory (I) is now separate from the Bag (B, items only). Gear Inventory has purpose filters, quality/element/slot filters, search, sort by power, Sets tab and Stash tab.
- **Phones:** HUD restacks for narrow screens; the menu row scrolls sideways.
- **Performance:** fast HUD fields refresh every 120 ms; everything else only on a real change or once per second. Each window subscribes only to the data it shows.

## V6.1 — Balance Patch

- **Foes track you live.** Enemy stats re-read your power 4 times per second.
- **Base damage up ~40%:** normal 6%→8.5%, boss 7.5%→10.5%, witch 6.5%→9%, bounty 5%→7%, hunter 3%→4.2%, animal 3.5%→5%, minion 2.5%→3.5%.
- **Burning** lasts 15 s, no longer self-refreshes.
- **Potions** heal a % of max health (Potion 15%, Big Potion ~37%) — scale with you forever.

## V6 — World, Overmax & Camps

- **Veilreach is the overworld** (both modes). Classic sites moved to Hearthmere.
- **Every new life gets its own 500×500 world** from a random seed. Keep Current World toggle on the death screen.
- **Overmax stats:** levels, skills, account level, verse ranks and perks have no cap. Chance and reduction stats bend past old knees instead of hard-stopping.
- **32 skills** (up from 15): six activity skills and 11 element masteries added.
- **Last Man Standing** mode added.
- **TurboCircle Classic and War** replace the old TurboCircle modes.
- **Multiplayer removed.** Accounts, saves, leaderboards and the Discord bot remain.
- **New sounds:** all effects synthesised in `sfx-bank.ts`; old `fx1–fx7` files removed. FET master bus.
- **Gear purpose system:** each piece rolls a purpose (Gatherer's, Lucky, Farshot, Warded, Spirit-bound, Wanderer's).
- **Auras** added (13 aura verses, each toggleable, costs % of max health).
- **Enchantment categories:** Combat, Defense, Reach, Gathering, Fortune, Spirits, Travel. New enchantments: Reach, Aura Ease, Quick Hands, Prospector, Lumberjack, Forager, Spirit Bond, Wayfarer.

## V5 → V6 Migration

- All Grok-preview scaffolding removed (Better Auth, PGLite/Postgres, TanStack Start routes, Vercel output, base64 build step).
- All game source is now real source files — nothing generated at build time.
- Ghost slot system removed. Points refunded.
