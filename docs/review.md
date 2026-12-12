# Hungry Kitty Uprising: design and architecture review

December 2026. This reviews `indigoape/hungry-kitty-uprising` at `tidy/bring-in-latest-work` (PR #1).

**How it was checked:** I read all of the code and data files. I ran the game on Arcade 2.6.17 with a script that presses keys, saves screenshots, and plays level 1 with a simple bot. The bot cleared level 1 (3 kitties, no enemies) in about 25 seconds with no wasted treats. Using only the basic attack, it cleared level 2 (15 kitties, 5 goblins) in about 150 seconds and was never in danger: HP rose from 100 to 120 thanks to rank-ups, and 18 pats kept the goblins off. During level 2 its XP went from 51 to 491. Only 30 of that came from feeding and 50 from the level bonus; most of the rest came from about 18 goblin kills. It also spent about 45 seconds stuck making no progress, probably on treats it couldn't reach.

## 1. What the game is

You're a carer in an open field with a house and a river. Hungry kitties wander about. Apples lie around the map (green and flashing). Walk over one to pick it up. Then drop it (K) near a kitty. A kitty that's fed twice in a row is happy and fades out. A level is cleared when every kitty is fed. Goblins chase you and scare kitties off while they're eating. Later levels add shooters, a bloater that steals treats, slime traps, and a boss called Norris at the end. You earn XP to unlock moves, and you change moves at a bench in the house.

**The core idea is strong and unusual:** a caring game under pressure, where violence is only there to protect the feeding. Keep that at the centre.

## 2. Game design

### What works
- **The two-treat rule.** After one treat a kitty turns blue and waits 3 seconds for a second. Miss it and the kitty sulks, and the treat is thrown back onto the map. That's a good tension mechanic.
- **Goblins targeting eating kitties.** This creates a real "guard the meal" moment.
- **The bloater.** It steals treats, swells up when you're close, bursts into slime, and is only open to attack after bursting. That's a readable rhythm.
- **The boss pattern.** Horizontal attack, then vertical, then seeking, then a 4-second window to hit back. It's a classic, fair structure.
- **The house as a safe spot.** Enemies can't see you inside. A good idea, but it's not explained anywhere in the game.
- **The audio ideas.** Footsteps that change with terrain, river sound placed in the world, stereo meows, and battle music that crossfades in. These are good instincts.

### Problems, most important first
1. **XP comes from killing, not feeding.** A fed kitty gives 2 XP. A goblin gives 20 (max HP × attack). In the bot's level 2, feeding earned 30 XP and goblin kills earned roughly 360. Goblins respawn straight away, so farming goblins is the best way to level up. That pulls players away from what the game is about. Fix: make feeding the main source of XP and give fights a small bonus.
2. **Fighting doesn't move you forward.** Enemies are topped back up to their starting number every frame. Killing one gives some XP and a moment's quiet, then another appears. Either stop respawning during a level, or make it slow and say so on screen.
3. **You can't see where anything is.** The camera shows about 10 × 6 tiles of a 64 × 48 map, which is about 2% of it. Kitties and treats are off-screen nearly all the time, with no pointer, minimap or count. Zoom out (roughly 2×) and add edge-of-screen arrows for hungry kitties.
4. **Dropped treats go off very fast.** A dropped treat is edible for 1.5 seconds, then turns green and the kitty won't eat it. It doesn't help that the code calls the green state "decayed". You have to be almost on top of a kitty. The bot only fed reliably by dropping within 250 px, with the kitty's notice range at 500 px. Try 3 to 4 seconds and show a clear countdown on the treat.
5. **Death is a dead end.** "YOU HAVE DIED" appears and nothing else happens. There's no retry and no return to the menu, so you have to quit through the pause menu. `GameOverView` exists but is never used.
6. **The pace is uneven.** Level 1 has 3 kitties (that 3 looks like a testing value), then level 2 jumps to 15 kitties and 5 goblins. Level 6 is the boss alone. Aim for a smoother rise, with one new idea a level.
7. **Moves unlock too fast, and fights are too easy.** Because goblin kills give so much XP, the bot reached rank 17 by the end of level 2 and had already unlocked heal, ranged and shock. The basic pat hits everything within 200 px and does 2 damage (strength 2), which kills a goblin (2 HP) in one hit. Stamina stayed full the whole time. "Fire spiral" and "scare kitty" are created but never unlocked, and "scare kitty" has no use.
8. **Levels lose enemies to rounding.** Counts are `int(ratio × amount)`, which always rounds down. Level 3 asks for 7 enemies and gets 6; its one shooter never appears. Level 4 gets 10 of 12, and level 5 gets 14 of 15. Use whole counts in the data rather than ratios.
9. **Saves are thin.** You can only save at the bench. HP isn't kept, and loading restarts the level, so it isn't clear what's actually saved. Autosave at the start of each level instead.

### Bugs found while reading
- **Kitties only notice the last treat in the list.** `Kitty.locate_treat` resets the target to `None` for every later treat. It works mostly by luck, because the newest treat is usually last.
- **The XP bar's maths is wrong.** It divides "XP since the last rank" by "XP still needed" rather than by the gap between ranks. You can see it in the screenshots: the bar is empty at 0 of 4 XP and fills too early. Ranking up also needs XP strictly *greater than* the threshold.
- **Thrown-back treats only land in one area.** When a kitty sulks, its treat lands only in the top-right of the map, because of hard-coded offsets of 1304 and 1823.
- **The game runs at frame speed, not real time.** Every timer adds a fixed 1/60 rather than the real frame time, and sprinting drains 1 stamina a frame. On a slow machine the whole game slows down. On a 120 Hz display, timers and sprint drain could run twice as fast.
- **Running from another folder.** The commit "fixed load sound so code can be ran from source code" still reads files relative to the current folder, so running from anywhere else still fails.
- **Files are written into the game's own folders.** `terrain_mapping.json` is rewritten every time the game starts, and the save goes into `resources/saves/`. Both will break once the game is packaged, because those folders are read-only.

## 3. Controls

The keys are WASD to move, Shift to sprint, Space to attack, J for special, H for heal, I for scare, K to drop a treat, L to pick one up, `.` for the alternative move set, the arrow keys to choose a target, E for the bench and Esc to pause.

- **The keys are spread out and given meaning by their letters.** H, J, K, L and I sit under the right hand while the left hand is on WASD. You can't reach them without letting go of movement. Use left-hand keys instead: Space to attack, Q for special, F to drop a treat, R to heal, and E to interact. The arrow-key targeting can go in favour of auto-targeting the nearest enemy, or mouse aiming (the code has a mouse-aim move already).
- **Holding L to pick up treats** competes with the automatic pick-up of green treats. Pick up everything by walking over it and drop the L key.
- **Holding `.` for alternative moves** is hard to find and awkward. Either drop alternative slots for now or put them on Tab.
- **Sprint is very short.** It drains 60 stamina a second and refills at 10, so a full bar lasts 1.7 seconds and takes 10 seconds to refill (3.3 standing still). Walking is already fast at about 1,100 px a second. Slow the walk a little, and make sprint last longer and cost less.
- **There's no gamepad support.** Arcade supports controllers, and a twin-stick layout suits this game.
- **Nothing in the game explains the controls.** The only on-screen hint is the "E" at the bench.

## 4. Look, sound and presentation

Your direction: the characters in the cat-hat style, the world in your tilemap style, and everything polished. A new title, menus and music.

- **The player sprite has to be replaced.** `lyra.png` (the current player) looks like Lyra from Pokémon HeartGold/SoulSilver. `link.png` looks like Zelda's Link. Neither can go in a release. The player should be a new character in the cat-hat style.
- **Other assets to replace or check.** The Minetest textures (CC BY-SA, needs credit), the Fluffy Mist, Snuglet and Gwibble fonts (licences unclear), and the Gobu and Noodi sprites (where did they come from?).
- **The HUD.** The bars bottom-left have no labels. HP is red, stamina green, and the three move bars per slot (active, cooldown, charge) are hard to tell apart. The level and treat text is dark and see-through on dark grass. Redo it as one clear panel with icons, plus a kitties-left counter.
- **The title** "( Hungry Kitty Uprising | A BestKitty Game )" becomes Indigo Ape branding. The title image and landscape need redrawing to match the new art.
- **The menus** are default flat Arcade buttons. The bench screen mixes "save" with choosing moves. Restyle them, and add a settings screen (volume, controls, display), a how-to-play page, credits, and a game-over screen with Retry.
- **The music.** `hkusong1` and `battlemusic1` are about 20 MB of WAV between them. Convert them to OGG. The crossfade idea is good, but the battle music is triggered within 1,024 px of an enemy, which is nearly always the case once goblins respawn.
- **Hitting things doesn't feel like much.** The pat is a purple ring and a tint. Add a little screen shake, knockback and a hit sound on each enemy hit.

## 5. Architecture, against code-standards and python-standards

The Trail of Bits `modern-python` skill isn't installed in this session, so for that part I followed its published guidance: uv, ruff, ty, pytest, prek and the src layout.

### Where it stands
| Standard | Now |
|---|---|
| uv, `pyproject.toml`, `uv.lock` | No. There's a cx_Freeze `setup.py` and no pinned dependencies. Arcade 2.6.17 needs a pyglet 2.0 development release. |
| src layout, one importable package | No. `main.py` adds itself to `sys.path`. There are two import roots (`data.color` and `src.data.color`), which loads the same module twice. |
| ruff, ty, prek, CI | None. |
| Tests (pytest, Hypothesis) | None. |
| Layers enforced by import-linter | No layers. `sprites` imports `moves` and `moves` imports `sprites`. `utils.level` imports `sprites`, and `data.constants` imports `utils`. |
| Version and CHANGELOG | Neither. `setup.py` says 1.0. |
| Versioned contracts | The save file and the JSON data have no schema or version. |
| Clean repo | `.pyc`, `.DS_Store` and large WAVs are committed. |

### Structural problems
- **`views/game.py` is 800 lines and does five jobs:** input, the HUD, music, level flow and saving. `Player` is 400 lines and also builds the move list.
- **Game rules are tangled up with Arcade sprites.** Hunger, treat decay, XP, damage and level composition all live inside `arcade.Sprite` subclasses, so none of them can be tested without a window.
- **Copied code.** `get_volume_from_player_pos` is copied into four classes. The border drawing is four near-identical blocks. Each action key repeats the same primary-or-alternative logic.
- **JSON is re-read per object.** Every kitty, enemy and move opens and parses its own JSON file when it's created.
- **Work at import time.** `data.constants` loads the map file as soon as it's imported.
- **Magic numbers.** The house rectangle is `2688..3712 × 1792..2688`, the first slime sits at `1260, 1024`, and the sulk-spawn offsets are hard-coded. These belong in the Tiled map as objects.
- **Stringly-typed lookups.** Enemy types are dispatched on `"0"` to `"4"`. Ratio `"1"` (Noodi) has no class, so giving it a non-zero ratio would crash.
- **Monkey-patching.** Moves are switched off indoors by swapping `do_move` for a lambda.

### Proposed shape
One package, `src/hungry_kitty/`, in four layers that import-linter enforces from the top down:
1. **`app`.** The Arcade window, views and HUD, input mapping, and audio playback.
2. **`world`.** Sprites and their animation, reading game state from the rules layer.
3. **`rules`.** Plain Python with no Arcade: kitty hunger and the two-treat rule, treat freshness, stamina, damage and resistance, XP and ranks, level composition, the boss phase cycle. All of it time-based, using real `dt`.
   The rules depend on small interfaces (`typing.Protocol`), not on Arcade. Examples: `Clock` (gives `dt`), `Intent` (move, sprint, drop treat, attack, from keys, a gamepad or a bot), `WorldQuery` (nearest treat, what's within range, terrain at a point) and `Events` (kitty fed, treat dropped, player hit, which the app layer turns into sounds and effects). This is SOLID's dependency inversion and interface segregation. With it, the same rules run under the real game, a headless test, or the scripted bot used for this review. The current `if key == ...` blocks become one mapping from keys to intents. Each enemy and move type then becomes a small class behind a shared interface, rather than being dispatched on `"0"` to `"4"`.
4. **`content`.** Typed models (pydantic or dataclasses) loaded once from the JSON, with each file's schema exported and versioned. Files are read with `importlib.resources`; saves go to a per-user folder via `platformdirs`.

### Tests worth writing first, Hypothesis where marked
- **Ranks:** XP to rank never goes down, and each threshold reached gives exactly one rank-up (Hypothesis).
- **Levels:** spawned counts add up to the level's amount, for any data (Hypothesis). This catches the rounding bug.
- **Treats:** a treat's freshness never goes backwards, and the result is the same however `dt` is split into frames (Hypothesis). This catches the frame-speed problem.
- **Saves:** writing then loading a save gives back the same state, and an old save version gets migrated or politely refused (Hypothesis).
- **Kitties:** the hunger rules as plain examples. Two treats within the time limit makes a fed kitty. One treat then a timeout gives a sulk, the treat count goes back to 0, and one treat is put back.

## 6. Suggested order
1. Tooling: uv, ruff, ty, prek and CI. Untrack `.pyc` and `.DS_Store`. Add a version and CHANGELOG.
2. Credits and licences, and swap out the Pokémon and Zelda sprites (placeholders are fine at first).
3. Pull the rules into `rules/` with tests. Fix the bugs above as the tests find them.
4. Port to Arcade 3, using `archive/upgrading-to-arcade-3` as a checklist.
5. Design pass: XP from feeding, respawn, camera and pointers, treat timing, controls, death screen, level curve.
6. Art, audio and menus pass: the cat-hat characters, the polished tilemap, the Indigo Ape title, the new menus and HUD, and the music as OGG.
7. Packaging (Mac and Windows), then the v1.0.0 release.
