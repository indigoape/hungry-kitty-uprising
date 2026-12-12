# Hungry Kitty Uprising: roguelite design pitch

12 December 2026 · Main copy: [the Claude Doc](https://claude.ai/artifact/QxG3Fp1sv3tiN54tw7QA5d). Edit there; this file is a snapshot.

## Summary

Hungry Kitty Uprising should become a short-run roguelite about caring for a neighbourhood's stray cats while goblins move in. A run is one night of 20 to 30 minutes along a route of five steps, most of them small areas. You feed the cats in each area before the goblins build up, then pick a route to the next. Fed cats can join you as followers with perks, and those followers are what make each run different. Fighting is there to protect the feeding, never as the main source of progress.

The current code is a 2024 prototype of the core idea. This pitch keeps that idea and rethinks everything around it: structure, cats, enemies, maths, art, music and menus.

**Decisions needed:** agree the direction, then the decisions at the end, each with a recommendation. Nothing gets built until the vertical slice is agreed.

## Where the game is now

The prototype proves the core idea but rewards the wrong things. A December 2026 review read all the code and had a bot play levels 1 and 2. The code is in [indigoape/hungry-kitty-uprising](https://github.com/indigoape/hungry-kitty-uprising).

- **Worth keeping:** the two-treat rule (a kitty waits 3 seconds for a second treat, then sulks), goblins that target eating kitties, a bloater that steals treats, a boss with an attack cycle, the house as a safe spot, and terrain-aware footsteps.
- **XP comes from killing.** A fed kitty gives 2 XP and a goblin 20. On level 2 the bot earned 30 XP from feeding and about 360 from goblins.
- **Fights are too easy.** The basic attack kills a goblin in one hit, and the bot's health never dropped.
- **You can't see where anything is.** The camera shows about 2% of a 64 × 48 tile map, with no pointers.
- **Dropped treats go off in 1.5 seconds.** Treats in water never count.
- **No game-over flow,** cramped controls (H, J, K, L, I and `.`), and borrowed sprites that can't ship (Lyra from Pokémon, Link from Zelda).
- **Architecture:** no tooling or tests, and the game rules are tied to Arcade sprites. Proposed: four layers, with the rules behind small interfaces.

## Comparison: the measured roguelites

Four of the five reference games were measured from their wikis (grade C: a secondary source). Cult of the Lamb could not be measured, and no source gave run lengths, so those cells are open rather than guessed.

| Game | Run shape | Upgrade pick | Regular enemy types | Climaxes | Meta progression |
| --- | --- | --- | --- | --- | --- |
| Hades | 4 regions; the first three have about 12 chambers each | 1 of 3 boons | 8 / 13 / 9 / 5 by region | 1 boss per region (4 a run); miniboss pools of 3 / 2 / 2 / 5 | Darkness spent on 12 talents, each with an alternate |
| Slay the Spire | 3 acts plus an optional fourth; about 17 floors an act (derived) | 1 of 3 cards after each fight; 1 of 3 boss relics after acts 1 and 2 | 9 / 14 / 10 by act | Pool of 3 elites an act; 1 boss an act | Not found |
| Vampire Survivors | 1 stage on a timer (30 min on Mad Forest) | 1 of 3 on level-up, sometimes 4; 6-item cap | About 15 on Mad Forest | 22 timed boss spawns, about one every 1 to 2 min | Gold buys 27 permanent PowerUps |
| Dome Keeper | Repeated cycles of mining then a wave (about 60 to 130 s a cycle); 2 to 5 nodes, then the relic | 1 of 2 gadgets, or cobalt | 22 in the whole game | No boss; a final wave | Wins unlock supplements and modes |
| Cult of the Lamb | Not measured | Not measured | Not measured | Not measured | Not measured |

Sources: [hades.wiki.gg Boons](https://hades.wiki.gg/wiki/Hades:Boons), [hades.wiki.gg Mirror of Night](https://hades.wiki.gg/wiki/Hades:Mirror_of_Night), [Fextralife Hades enemies](https://hades.wiki.fextralife.com/Enemies), [gamepressure Hades structure](https://www.gamepressure.com/hades/underworld-structure/zdebb4), [Slay the Spire bosses](https://slaythespire.wiki.gg/wiki/Bosses), [elites](https://slaythespire.wiki.gg/wiki/Elites), [map locations](https://slaythespire.wiki.gg/wiki/Map_Locations), [monsters](https://slaythespire.wiki.gg/wiki/Monsters), [Vampire Survivors stages](https://vampire.survivors.wiki/w/Stages), [level up](https://vampire.survivors.wiki/w/Level_up), [Mad Forest](https://vampire.survivors.wiki/w/Mad_Forest), [PowerUps](https://vampire.survivors.wiki/w/PowerUps), [Dome Keeper relic hunt](https://domekeeper.wiki.gg/wiki/Relic_Hunt), [gadgets](https://domekeeper.wiki.gg/wiki/Gadgets), [enemies](https://domekeeper.wiki.gg/wiki/Enemies).

**Where they agree (likely rules)**

- Upgrade offers are small: pick 1 of 3 (1 of 2 in Dome Keeper).
- Each area ends in one climax: a boss, or a final wave.
- About 8 to 15 regular enemy types an area, with some carried into later areas.
- One main meta currency, spent on permanent unlocks.

**Where they differ (choices)**

- **Areas a run:** several escalating areas (Hades, Slay the Spire) give variety and pacing; one area that escalates over time (Vampire Survivors, Dome Keeper) is cheaper to build and gives a tighter loop.
- **What raises the danger:** the clock (Vampire Survivors), or the player's own greed (Dome Keeper scales each wave by how much was mined).

**Where we sit**

- **Areas:** 4 areas from the route map, then Norris. This follows Hades and Slay the Spire, because the neighbourhood is the source material.
- **Loop inside an area:** Dome Keeper's two phases fit best: feed the cats, then hold off the goblins. Greed (staying to feed more cats) can raise the next wave.
- **Picks:** 1 of 3, following the rule.
- **Enemy types:** 4 to 6 an area, from the 5 goblin roles plus variants. This is below the range, a deliberate choice for a small team; elite variants can close the gap later.
- **Climaxes:** one miniboss an area, and Norris at the end, following the rule.

**Open:** Cult of the Lamb, and run lengths for all five (to be timed from play or footage, grade B).

## Run structure

A run is one night of 20 to 30 minutes: five steps from dusk to a finale with Norris at dawn. At each step you choose the next box on a route map, so every run takes a different path.

*Diagram: one example route of 5 steps (dusk, two area choices, breaks, then Norris). See the Claude Doc for the drawing.*

- **Areas** are small maps built from tilemap chunks put together from a seed, about two to three screens across rather than today's 64 × 48 tiles. An area ends when every cat there is fed. Target: 3 to 4 minutes each.
- **Breaks** between areas: the corner shop (special treats), the bench (rest, swap moves, save), and events (a short choice with a trade-off).
- **Night falls as the run goes on.** Later steps are darker, with more goblins out.
- **Losing.** Your health runs out, or too many cats in an area flee for good. You keep the run currency for unlocks and start again from dusk.
- **Saving.** The game saves automatically at every break, so a run can be stopped at any point between areas.

## Cats

Each cat type is a small puzzle about how to feed it, and every fed cat can join you. Five types are enough for launch. Each adds one rule to the base loop of walking a treat to a hungry cat.

| Cat | Treats to feed | Its rule | Joins as | Follower perk (first idea) |
| --- | --- | --- | --- | --- |
| Kitten | 1 | Impatient: wanders off if not fed within about 20 s of noticing you | Common | Squeezes through fences and fetches treats from places you can't reach |
| Moggy | 2 | Today's two-treat rule: one treat, then a short wait for the second | Common | Meows when a hungry cat is nearby, and points to it |
| Old tom | 3 | Slow and patient; goblins can't scare him off a meal | Uncommon | Guards a feeding spot: goblins avoid it |
| Feral | 2 | Runs from you; lure it with a trail of treats | Uncommon | Hisses: goblins nearby are slowed |
| Posh cat | 1 special | Only eats fish from the corner shop | Rare | Brings a fish back now and then |

**Needs over time, not a single hunger bar.** Every cat has hunger and trust. Trust rises when you feed it and falls when it's scared. A cat with low trust won't come near you, which brings in Barley Lane's needs idea without a full simulation.

**Followers.** You can bring up to three followers into an area, and the rest wait at home. Followers can be scared off and come back after the area is done, but they're never killed. That keeps the game kind and avoids grief. Naming a follower is optional and stays with it for the run.

**Water.** Treats that land in water can't be eaten, as today. The river becomes a deliberate obstacle with bridges, not a trap that wastes treats by accident.

**Finding cats by their meows.** The main way to find a hungry cat is by ear, not by a marker on screen.

- Each hungry cat meows from where it is. Its meows are panned left or right and get quieter with distance, so you can walk towards the sound.
- The hungrier the cat, the more often and more urgently it meows. A fed cat purrs, and a sulking cat goes quiet.
- Each cat type has its own meow (a kitten's squeak, an old tom's low yowl), so you know which puzzle is waiting before you see it.
- Goblins and the music duck under the meows, so the meows stay clear in a busy area.
- **For players who can't hear them:** a small direction marker at the screen edge pulses with each meow, like a subtitle for the sound. It is on by default when the game is muted, and can be switched on in the accessibility settings at any time.

## Enemies, minibosses and the finale

Each goblin type attacks a different part of the feeding loop, so the player reads its job at a glance. Three of the five come from the prototype. Goblins are driven off or knocked out, never killed on screen, which matches the game's kind tone.

| Goblin | Job | Attacks | Counter | From the prototype |
| --- | --- | --- | --- | --- |
| Snatcher | Thief | Grabs treats off the ground and runs | Knock it over to drop them | The bloater's treat stealing |
| Spooker | Disruptor | Scares eating cats off their meal | Guard the cat, or an old tom | Gobu |
| Slinger | Ranged | Throws mud at you from range | Close the gap; it flees when you're near | The shooter |
| Slimer | Area denial | Leaves slime that slows you and puts cats off | Go round it, or a follower clears it | Slime traps |
| Catcher | Hunter | Goes after your followers with a net | Free the follower before the net is carried off | New |

**Numbers per area.** Goblins arrive in waves that grow while cats are still hungry. Feeding cats calms an area: the fewer hungry cats, the fewer new goblins. No endless respawn at a fixed count.

**Minibosses.** Each area type has one, met at most once a run:

- **The Bloat** (allotments): swells up when you're near, bursts into slime, and can only be knocked down after bursting. It's the prototype's bloater, made bigger.
- **Big Spooker** (alley): screeches every few seconds and scares every cat in range.
- **The Net Boss** (market): carries a cage of caught cats; free them to win.

**The finale: Norris.** Keep the prototype's cycle of horizontal attack, then vertical, then seeking, then a 4-second opening. Add a phase change at half health, and have your followers help in the fight.

## Progression and the maths

The main rule: **feeding cats is the progress, not killing goblins.** In the bot run of level 2 today, about 360 of 440 XP came from goblins and 30 from feeding (our own measurement). The numbers below turn that round.

**In a run**

- Each fed cat fills the area's Fullness bar. A full bar ends the area and offers 1 of 3 upgrades.
- Goblins give no XP. They drop crumbs, the run currency, spent at the corner shop or bench nodes. Waves are finite and goblins don't respawn, so farming doesn't pay.
- Upgrades come from three pools: the carer (speed, carry more treats, throw range), the cats (appetite, defence, a new cat joining) and treats (heal, lure, slow).

**Between runs**

- One meta currency, earned from cats fed and areas cleared, never from kills.
- It unlocks things rather than raw stats: new cat types, new carers, new routes on the map, and starting perks. Any stat bonus stays small (a few per cent) so skill still decides runs.

**Balance targets**

| Measure | Target | Basis |
| --- | --- | --- |
| Run length | 20 to 30 min | Vampire Survivors' 30-minute stage (C); the others are still open |
| Area length | 3 to 4 min | Dome Keeper's cycle of about 1 to 2 min, run twice (D: estimate) |
| Upgrade picks a run | 8 to 10 | One an area plus level-ups (D: estimate; the references were not counted) |
| Share of progress from feeding | At least 70% | A design choice; about 7% today |
| Goblin types an area | 4 to 6 | Below the 8 to 15 range, by choice |
| First-run win rate | 10 to 20% | D: estimate, to be checked by bot runs and playtests |

**Formulas**

- Enemy count an area: round up, never down. Today `int(ratio * amount)` drops one goblin on levels 3 to 5.
- Goblin health about ×1.25 an area and damage about ×1.15, so area 4 is roughly twice as tough as area 1.
- All numbers live in one data file in the content layer, with property-based tests (Hypothesis): counts are whole numbers at or above the base, difficulty never falls from one area to the next, and the same seed gives the same run.

**Bot testing**

- Grow today's harness into a headless simulation behind the Clock and Intent interfaces, so a bot plays without a window.
- Run about 200 seeded bot runs for each balance change. Report run length, area times, where runs end and the share of progress from feeding.
- CI fails when a result leaves its target range.
- The same approach is proposed for Barley Lane in indigoape/barley-lane-rpg PR #175, so the two can share the design.

## Simulation ideas shared with Barley Lane

Borrow Barley Lane's ideas only where the player can see the result within a minute. A deep simulation the player never notices is cost with no return.

- **Needs:** each cat has hunger and trust, as in the Cats section. A follower that isn't fed between areas loses trust and may leave. This is the lightest version of Barley Lane's needs.
- **Utility AI for goblins:** each goblin scores its options (steal a treat, scare a cat, chase you, flee) and does the best one. Behaviour then comes from the scores, not hand-written scripts, and new goblin types are mostly new weights.
- **Night falling:** a run starts at dusk and ends at dawn. Each area is a step later in the night, darker, with more goblins out. It gives the run a clock and a reason for the music to build.
- **Shared interfaces:** the game rules depend on small interfaces (clock, intents, world queries, events), not on the engine. The same pattern is proposed for Barley Lane in [indigoape/barley-lane-rpg#175](https://github.com/indigoape/barley-lane-rpg/pull/175). Hungry Kitty can then act as the cheap 2D testbed for those ideas, and its bot can run thousands of seeded nights to check the balance.

Kept out for now: weather, cat relationships with each other, and goblin social structure. Each one could come later as a run modifier.

## Carers, look, music and menus

**Carers, not a full character creator.** You pick one of three carers at the start of a run, each with a different starting kit, plus cosmetic choices (hat, colours, a name). A full creator costs a lot of art for little play value.

- **The runner:** faster, with a longer sprint, and starts with fewer treats.
- **The baker:** starts with extra treats, and treats stay fresh longer.
- **The warden:** a stronger push-back, and goblins notice them from further away.

**Look.** The characters (carers, cats, goblins) use the cat-hat style. The world uses the existing tilemap style, built from chunks that join cleanly. Everything gets a polish pass: a lighting tint that darkens as the night goes on, small hit effects, and readable outlines. The current Minetest textures and borrowed sprites all go.

**HUD.** One clear panel: health, stamina, treats held, and "hungry cats left: 4 of 9". Hungry cats are found by their meows (see the Cats section), with an optional edge marker that pulses with each meow. Text in a readable font on a backing, not dark text on dark grass.

**Music.** Layered tracks that build with the threat: a calm layer, then tension, then fight, mixed live rather than crossfading two tracks. Each area type has its own theme, and the night gets fuller as the run goes on. Audio files ship as OGG.

**Menus and title.** The title screen belongs to the game: its own logo, drawn in the new art, without the organisation's colours or fonts. Indigo Ape appears around the game instead: a splash of about 2 seconds before the title, skippable after the first launch, and in the credits and on the store page as developer. Menus: new run, continue, carers, settings (volume, controls, display, accessibility), how to play, and credits. A run-end screen with what you fed, who joined you, and a Retry button.

## Vertical slice

The first build is one short run that proves the loop is fun, before any wider content. If testers don't want a second run, change the design before adding content.

**In the slice:** one area type (the allotments) in three seeded layouts, a short route of three areas, three cats (kitten, moggy, feral), three goblins (snatcher, spooker, slinger), followers with three perks, the Bloat miniboss, one carer, upgrade picks between areas, one music track in two layers, and placeholder art.

**Out of the slice:** the other areas, Norris, the meta progression, the other carers, and the finished art.

**Build order:**

1. Tooling and the rules layer with tests: cats, treats, stamina, picks, area calm, all running headless.
2. The bot harness running seeded areas, to check the numbers before anyone plays.
3. The play layer on Arcade 3: movement, camera and pointers, HUD, controls (keyboard and gamepad).
4. Followers and upgrade picks.
5. The Bloat, the route between areas, and the run-end screen.
6. Playtests with three to five people, and a short write-up.

**What proves it's fun:** testers start a second run without being asked; at least one follower combination feels strong; and the bot's numbers land on the targets in the maths section.

## Risks

| Risk | Why it matters | What limits it |
| --- | --- | --- |
| Scope grows | Five areas, five cats, five goblins, three minibosses, three carers, a finale and new art is a lot for a home project | The slice comes first; each later piece is its own issue, and some may never be built |
| Feeding isn't fun on its own | If the core loop is a chore, no number of features fixes it | The slice tests exactly this, with plain art, before anything else |
| Too much like a survivors game | The genre is crowded, and fighting could take over again | Progress comes only from feeding; goblins are driven off, not farmed |
| Art takes longer than the code | Two styles (cat-hat characters, tilemap world) need polishing to a release standard | Placeholders until the slice proves the loop; then art lands area by area |
| Arcade 3 limits | A smaller engine than Godot: fewer tools for lighting, particles and export | Check lighting and packaging early in the slice; Godot stays the fallback |
| Simulation creep | Barley Lane ideas could pull in depth the player never sees | Only ideas the player sees within a minute; the rest are modifiers later |

## Decisions

Each question has a recommended answer first. Answer them here, inline or as comments.

- [ ] **Direction.** Make it a short-run roguelite? Recommended: yes. The alternative is a fixed set of hand-made levels, as in the prototype.
- [ ] **Reference games.** Are these the right five to measure against? Recommended: yes (Hades, Slay the Spire, Vampire Survivors, Cult of the Lamb, Dome Keeper); swap any for one you know better.
- [ ] **Engine.** Stay on Python and Arcade 3? Recommended: yes for the slice, with a check on lighting and packaging in its first week. Godot only if Arcade falls short.
- [ ] **No killing.** Goblins are driven off, and followers are scared off but never lost for good? Recommended: yes. It keeps the tone kind and the progress about feeding.
- [ ] **Carers.** Three carers with cosmetic choices instead of a full character creator? Recommended: yes.
- [ ] **Slice scope.** Is the slice in the Vertical slice section the right first build? Recommended: yes, as written.
- [ ] **Art.** Placeholder art until the slice proves the loop? Recommended: yes; the cat-hat and tilemap art starts after the playtests.
- [ ] **Name.** Keep "Hungry Kitty Uprising"? Recommended: keep it for now, and review before the store page.
