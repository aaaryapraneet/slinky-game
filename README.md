# Slinky Stairs

A tiny, single-file 2D browser game: bounce a springy cartoon slinky down wooden
stairs inside a house, dodge hazards across 5 themed levels, earn trophies, buy
upgrades, rebirth for bigger rewards, and take on the storm boss in a sky ship.

No build step, no server, no dependencies, no external images or libraries —
everything lives in `index.html` (HTML + CSS + JS + Canvas).

## Play

- **Online (GitHub Pages):** https://aaaryapraneet.github.io/slinky-game/
- **Locally:** open **`index.html`** in any modern browser (Chrome, Edge, Firefox, Safari).

The online version is published automatically from `main` by GitHub Pages
(see `DEPLOYING.md`).

## Controls

| Input | Action |
| --- | --- |
| Hold **Space**, **Arrow Down**, **Arrow Up**, **Arrow Right**, click or tap | Squish the slinky and charge a jump **down** the stairs |
| Hold **Arrow Left** | Squish and charge a jump **up** the stairs (backwards) |
| Release | Spring into an arch over the next stair(s) and flip onto the landing stair |
| **BOING! / RETRY LEVEL / NEXT LEVEL ▶** button (or any key after a run ends) | Start a run / retry the level / go to the next level |
| **🗺️ Levels** button | Open the level menu (also where REBIRTH lives; pauses a run; closes with BACK, Esc or a backdrop click) |
| **🛠️ Upgrades** button | Open the upgrades shop (also pauses a run) |
| **World 2 (Upstairs):** hold **Space / Arrow Up / Arrow Left** or tap | Squish and charge a jump **UP** the stairs (towards the goal) |
| **World 2 (Upstairs):** hold **Arrow Down / Arrow Right** | Jump back **down** the stairs |
| **Boss level:** Arrow keys / WASD or click-tap-drag | Fly the sky ship around and dodge the boss's projectiles |

Hold longer = more power = a higher, longer jump (1–3 stairs down, 1–2 stairs up).

## Gameplay

- **House theme, one look per level** – every level has its own room backdrop and
  stair wood: Cozy Stairwell (wallpaper, window, clock, frames), Long Hallway
  (numbered doors and sconces), Candlelit Attic (rafters, round moonlit window,
  bare bulb, crates, cobwebs), Creaky Cellar (stone bricks, barred window, jar
  shelf) and Grand Staircase (crimson-and-gold damask, chandelier, arched window,
  carpet runner). The stairs are wooden planks with grain, knots and nailed
  nosings; the same fixed pool of stairs is recycled as it leaves the screen, so
  the wooden staircase still looks endless.
- **Standing spring coil** – the slinky always stands upright, squishes while you
  hold, and wobbles/bounces back upright with springy overshoot when it lands.
- **Arch-and-flip hop** – on release the trailing end stays planted while the
  leading end dives onto the next stair, stretching the coil into a rainbow arch;
  the trailing end then vaults over and lands on top, so the slinky flips
  end-for-end onto the landing stair like a real slinky walking downstairs.
- **Faces** – relaxed smile + blinks when idle, a concentrated face while
  charging (sweat drop and trembling at full charge), a wide-eyed "whee" face on
  the arch, a squeezed effort face during the flip, and a happy squashed grin on
  landing.
- **"Infinite" stairs** – a fixed pool of 18 stairs is recycled as it leaves the
  screen, so the staircase looks endless but is not actually infinite. The pool
  is a sliding window of 18 consecutive stair numbers kept around the player's
  stair (8 behind + player + 9 ahead), so stair numbers stay unique and the
  goal stair always exists when you get near it.
- **Stars + ⭐ star counter** – exactly **one star sits on every 3rd stair**
  (`STAR_GAP = 3`): never two stars on one stair, never a star on every stair,
  and none on the start stair, goal stair or beyond it. Collecting a star adds
  **+1 to the ⭐ pill** in the top bar (it no longer inflates the step counter);
  the ⭐ count is an all-time tally saved in `localStorage`
  (`slinkyStairs.stars.v1`) — it survives loads and rebirths.
- **Locked camera** – the view keeps the slinky in the middle of the screen at
  all times: every frame the world scrolls by exactly the slinky's movement, so
  even the longest, fastest hops (Quick Spring Lv 10 + Super Spring Lv 10 = an
  8-stair leap in a fraction of a second) stay centred and fully visible — the
  staircase scrolls at exactly the slinky's speed.
- **Levels + two worlds** – the game has two worlds, each with 5 stair levels
  and a boss (see the Levels table below). **World 1 · Downstairs** is the
  original climb down the house. **World 2 · Upstairs** has five different maps
  (moonlit tower, library, observatory, crystal cavern, cloudtop palace) and is
  longer and harder: you climb **UP** the stairs (hold Space / Arrow Up / Arrow
  Left / tap to hop up, Arrow Down goes back down), there are more stairs than
  any World 1 level, the hazards are faster and every level pays more. Your
  upgrades carry over from World 1 (and back). Win a level to unlock the next; the win screen lets you
  **RETRY LEVEL** or go to the **NEXT LEVEL ▶**. The 🗺️ **Levels** button (top
  bar, or beside BOING! on the cards) opens the level menu with a tab for each
  world; picking a level starts a fresh run on it. Opening the level or upgrades
  menu mid-run pauses the game and the timer. Progress is saved in
  `localStorage` (`slinkyStairs.levels.v1`).
- **Rebirth** – the bottom of the Levels menu tracks your *total trophies earned*
  (all-time, never spent). Once you've earned **10 in total** you can **REBIRTH**
  (press the button twice to confirm): it resets everything you own — trophy
  balance, all upgrades and level progress — and in return **adds one to the
  trophy multiplier** every level pays out: 1 rebirth = ×2, 2 = ×3, 3 = ×4,
  4 = ×5, and so on **forever** (one step per rebirth, never exponential), and
  unlocks the **Boss level**. Each further rebirth needs 10 more total trophies
  (10, 20, 30, ...).
  - Next to **REBIRTH** there is a **MAX REBIRTH** button: instead of pressing
    REBIRTH over and over, it performs the most rebirths your all-time trophy
    total allows in one go — `floor(total trophies / 10) − current rebirths`
    (e.g. 30 total trophies from 0 rebirths = 3 rebirths at once → ×4; 75 total
    from 2 rebirths = 5 at once → ×8). It resets trophies, upgrades and level
    progress just like a normal rebirth. Both buttons ask you to tap again to
    confirm.
  Rebirths, lifetime trophies and boss wins are saved in `localStorage`
  (`slinkyStairs.rebirth.v1`); personal best times are kept.
- **Boss levels** – both worlds end with a sky-ship fight against a storm boss:
  a storm cloud with fire tufts, an angry face and a spinning tornado belly. You
  fly a **sky ship** (the slinky is the pilot inside the glass dome) and dodge
  everything the boss throws — water blobs, fireballs and mini tornadoes — until
  the **STORM POWER** bar runs out. Get hit and your shield (if you own one)
  absorbs it, otherwise the run ends. Higher rebirths mean more projectiles per
  volley, faster throws and a shorter gap between volleys.
  - 🌩️ **World 1 boss: Storm Staircase** – unlocked with your first rebirth;
    lasts ~21 s and pays **10 trophies × your rebirth multiplier**. **Beat it 3
    times** to open World 2 · Upstairs.
  - 🌩️ **World 2 boss: Storm Summit** – unlocked by beating the World 1 boss 3
    times **and** having **5 rebirths** and **30 trophies earned in total**;
    longer (~25 s), faster, with an extra projectile per volley and pays **25
    trophies × your rebirth multiplier**.
  - **Ship controls:** Arrow keys or WASD to fly, or click/tap-drag on the canvas
    to steer toward the pointer. One key press (or tap) restarts after a loss.
- **Hazards** – every hazard targets the stair you were standing on when its
  warning ends: leave that stair (hop up, hop down or jump away) before it
  strikes and you're safe. A banner at the top-right announces each one.
  - 🌊 **Wave** – climbs onto your stair from the stair below.
  - 🌪️ **Tornado** – sweeps down from the stair above, then spins in place on
    your stair for a while.
  - 🔥 **Fire** – your stair glows and sizzles, then bursts into flames for a
    moment.
  Shields (see Upgrades) absorb hazard or boss hits — up to 3 per run with Wave Shield Lv 3.
- **Timer + per-level leaderboards** – a live timer runs in the top bar. **Every
  level has its own top-3 leaderboard** (12 boards: World 1 levels 1–5 + boss,
  World 2 levels 1–5 + boss), so a long level never shares a board with a short
  one. The card's leaderboard is titled with the current level (e.g. "WORLD 2 ·
  LEVEL 3 · PERSONAL BEST TIMES"), the **Best:** pill in the top bar shows the
  current level's best time, and each row in the Levels menu shows that level's
  own best time (⏱). Saving a run only updates the board of the level you played.
  Saved in `localStorage` (`slinkyStairs.leaderboards.v2`) per browser/origin.
  (The older single shared board `slinkyStairs.leaderboard.v1` is no longer used.)
- **Trophy counter** – the 🏆 pill in the top bar is your spendable trophy
  balance: each win pays that level's reward and purchases in the shop subtract
  from it. It is saved in `localStorage` (`slinkyStairs.trophies.v1`) so it
  carries across loads (it resets only when you rebirth). Losing a run does not
  add a trophy.
- **Upgrades shop** – click **🛠️ Upgrades** (top bar during a run, or the
  Upgrades button on the start / win / game-over card) to open the shop. Spend
  trophies on upgrades; opening the shop pauses a run (the timer pauses too).
  Owned upgrades are saved in `localStorage` (`slinkyStairs.upgrades.v1`).
- **Slinky Shop (⭐ stars)** – the shop modal has two tabs: **🛠️ Upgrades**
  (trophies) and **🐍 Slinky Shop** (stars). Open the Slinky Shop with the
  **🐍 Slinkies** button on the card, the **🐍 Slinky Shop** tab, or by tapping
  the **⭐** pill. You can buy (or switch between owned) **17 different
  slinkies**; each one changes your slinky's look, and its handling:
  - **Size** scales how big the coil is drawn (bigger slinkies also grab stars
    from a little further away).
  - **Speed** speeds up charge-up and the arch/flip animation.
  - **Reach** multiplies jump distance (on top of Super Spring).
  Buying one equips it straight away; owned slinkies stay yours (they are not
  reset by rebirthing), saved in `localStorage` (`slinkyStairs.slinkies.v1`).

### Levels

| Level | Name | Backdrop & look | Stairs | Trophy reward | Hazards |
| --- | --- | --- | --- | --- | --- |
| 1 | Cozy Stairwell | Striped wallpaper, curtained window with sky, framed pictures, wall clock; golden wood stairs | 30 | 🏆 1 | 🌊 wave |
| 2 | Long Hallway | Sage hallway with three numbered paneled doors, brass knobs, warm wall sconces, crown molding; walnut stairs | 42 | 🏆 2 | 🌊 wave + 🌪️ tornado |
| 3 | Candlelit Attic | Rough plank walls, A-frame rafters and collar beam, round night-sky window with moon, bare hanging bulb, crates, cobwebs; pale pine stairs | 54 | 🏆 3 | 🌊 wave + 🌪️ tornado + 🔥 fire |
| 4 | Creaky Cellar | Cold stone brick walls, ceiling joists, barred window with a light shaft, shelf of jars, cobweb; dark oak stairs | 68 | 🏆 4 | all three, 1.25× faster |
| 5 | Grand Staircase | Crimson damask wall with gold lattice, chandelier, arched window with drapes, gilded frames, dark wainscot; mahogany stairs with a crimson-and-gold carpet runner | 84 | 🏆 5 | all three, 1.5× faster |
| 👹 Boss | **Boss: Storm Staircase** (unlocked by rebirthing) | Stormy sky arena, sky-ship flight | Boss fight (~21 s, survive) | 🏆 10 (× multiplier) | the boss throws 🌊 water, 🔥 fire and 🌪️ tornado projectiles |

All rewards are multiplied by your rebirth multiplier (×1, ×2, ×3, ×4, ×5, ... — one more per rebirth).
Win a level to unlock the next one in that world. Beating level 5 clears that
world's stair levels ("You beat every level!"), and you can keep replaying any
unlocked level for faster times and trophies. Rebirth resets the stair levels of
both worlds back to level 1 (and wipes trophies/upgrades) but keeps the bosses
unlocked, upgrades every reward by your multiplier, and needs 10 more total
trophies each time. Boss wins are kept through rebirths.

#### World 2 · Upstairs (unlocked by beating the World 1 boss 3 times)

| Level | Name | Brand-new map | Stairs (climb UP ↑) | Trophy reward | Hazards |
| --- | --- | --- | --- | --- | --- |
| 1 | Tower Climb | Moonlit round stone tower: arched night windows with moon and stars, two glowing wall torches, hanging star banner; lilac-grey stair wood | 40 | 🏆 4 | 🌊 wave + 🌪️ tornado, 1.2× faster |
| 2 | Library Ascent | Towering library: two tall bookshelves packed with colourful books, a rolling ladder, a sunset arched window and a green reading lamp; oak stairs | 56 | 🏆 6 | all three, 1.35× faster |
| 3 | Observatory Steps | Open starry night sky with twinkling stars, constellations, a big moon, dark dome ribs and a brass telescope on a tripod; blue-teal stairs | 72 | 🏆 8 | all three, 1.5× faster |
| 4 | Crystal Cavern | Dark cave with stalactites, glowing crystal clusters (pink, green, cyan, purple) and drifting light motes; teal stone-like stairs | 90 | 🏆 10 | all three, 1.7× faster |
| 5 | Cloudtop Palace | Sunrise above the clouds: glowing sun, rainbow, floating clouds, ivory pillars with gold capitals and golden sparkles; crimson-runner stairs with gold braid | 110 | 🏆 12 | all three, 1.9× faster |
| 👹 Boss | **Boss: Storm Summit** (needs 5 rebirths + 30 total trophies) | Stormy sky arena, sky-ship flight | Boss fight (~25 s, survive) | 🏆 25 (× multiplier) | faster, more projectiles per volley |

World 2 has its own set of maps — none of them reuse a World 1 room — and every
World 2 level is **longer than any World 1 level** (40 → 110 stairs). In World 2
the stairs also scroll the other way: your slinky starts near the bottom and the
goal is **above** you, so uphill hops cover fewer stairs per jump — it's a lot
harder than going down. Everything you bought in the shop carries over between
worlds: your upgrades (and trophies/rebirths/boss wins) are shared by both
worlds and are only reset if you rebirth.

### Upgrades

| Upgrade | Cost (trophies) | What it does |
| --- | --- | --- |
| 🛡️ **Wave Shield** | **3 levels**: 3, 5, 7 | Blocks one hazard or boss hit per level: Lv 1 = 1 shield, Lv 2 = 2, Lv 3 = 3 per run. The 🏆 pill shows `🛡️ N` while shields remain. |
| ⚡ **Super Spring** | **10 levels** — Lv 1: 3, then +2 each level: 3, 5, 7, 9, 11, 13, 15, 17, 19, 21 | Higher, further jumps. Full-squish reach grows smoothly from 3 stairs down / 2 up (Lv 0) to **8 stairs down / 5 up at Lv 10**, with a taller, longer arch. |
| 💨 **Quick Spring** | **10 levels** — Lv 1: 2, then +2 each level: 2, 4, 6, 8, 10, 12, 14, 16, 18, 20 | Springs and unsprings faster each level: charge builds quicker (about ×2.2 at Lv 1, practically instant by Lv 10) and each arch/flip finishes sooner (up to ~4.6× faster), plus the landing wobble settles faster. |
| 💰 **Tip Jar** | **3 levels**: 4, 6, 8 | Every win pays +1 extra trophy per level (Lv 3 = +3), added before your rebirth multiplier — bosses included. |
| 🕰️ **Slow-Mo Clock** | **5 levels**: 5, 7, 9, 11, 13 | Hazards appear and move **8% slower per level** (Lv 5 = 40% slower — longer warnings, longer gaps, slower waves/tornadoes/fire). Boss projectiles fly 8% slower per level and throws have longer gaps. |

### Slinky Shop (costs ⭐ stars)

| Slinky | Cost | Size | Speed | Reach | What it's good for |
| --- | --- | --- | --- | --- | --- |
| 🌸 Classic Pink | free | ×1 | ×1 | ×1 | The balanced original |
| 🐜 Tiny Slinky | ⭐ 8 | ×0.6 | ×1.7 | ×0.85 | A lot faster, slightly shorter jumps |
| 🐭 Mini Slinky | ⭐ 12 | ×0.8 | ×1.35 | ×0.95 | A little smaller and quicker |
| 🦘 Bouncy Slinky | ⭐ 16 | ×1 | ×1.3 | ×1.15 | Faster and a bit further |
| 🟢 Slime Slinky | ⭐ 18 | ×1.05 | ×1.15 | ×1.1 | Gooey all-rounder |
| 🏎️ Speedy Slinky | ⭐ 22 | ×0.9 | ×1.9 | ×1 | Very fast charge & flips |
| 📏 Long Slinky | ⭐ 25 | ×1.25 | ×1.1 | ×1.25 | Taller coil, noticeably longer jumps |
| 👻 Ghost Slinky | ⭐ 26 | ×1 | ×1.2 | ×1 | Translucent, slightly faster |
| 🥷 Ninja Slinky | ⭐ 28 | ×0.85 | ×1.5 | ×1.05 | Quick and dark |
| 🥇 Golden Slinky | ⭐ 32 | ×1.05 | ×1.15 | ×1.15 | Shiny all-round upgrade |
| 🐘 Giant Slinky | ⭐ 38 | ×1.7 | ×0.9 | ×1.6 | Huge coil that jumps a lot further (a bit slower) |
| 🌈 Rainbow Slinky | ⭐ 42 | ×1.1 | ×1.2 | ×1.2 | Every ring a different colour |
| 🌋 Lava Slinky | ⭐ 48 | ×1.25 | ×1 | ×1.35 | Big jumps |
| 🧊 Ice Slinky | ⭐ 48 | ×1 | ×1.4 | ×1.1 | Fast and cool |
| 🦣 Titan Slinky | ⭐ 70 | ×2.1 | ×0.95 | ×1.85 | Colossal: the longest jumps |
| 🌌 Cosmic Slinky | ⭐ 78 | ×1.15 | ×1.35 | ×1.35 | Fast and far |
| 🕳️ Void Slinky | ⭐ 120 | ×0.85 | ×2 | ×1.45 | The ultimate: fastest and huge jumps |

Hop distance is capped at 8 stairs down / 5 up (`MAX_HOP_DOWN`/`MAX_HOP_UP`) so
even the biggest slinky + Super Spring Lv 10 still fits on screen under the
locked camera.

## Project layout

```
index.html    the whole game
README.md     this file
.gitignore    OS/editor junk
```

## Versions, branches and tags

The repo is set up so you can keep many versions side by side:

- **`main`** – the latest stable version (currently `v3.9`).
- **Tags / Releases** – each finished version is tagged, e.g. `v1.0`. Browse them
  on GitHub under **Releases** or **Tags**, and download the `index.html` from
  any version.
- **Branches** – for experiments or alternate versions:

```bash
# start a new version / experiment from main
git switch -c v2-winter-theme
# ...edit index.html...
git add index.html && git commit -m "Add winter theme"
git push -u origin v2-winter-theme
```

- **Preview a branch locally** – just check it out and open `index.html`; or keep
  copies in separate folders for quick A/B comparison.
- **Publish a finished version** – merge to `main`, then tag it and (optionally)
  create a GitHub Release:

```bash
git switch main
git merge v2-winter-theme
git tag -a v2.0 -m "v2.0 - winter theme"
git push origin main v2.0
gh release create v2.0 --title "v2.0 - Winter Theme" --notes "What changed..."
```

### Version history

| Version | Notes |
| --- | --- |
| `v1.0` | First GitHub version: standing spring coil, arch + flip hops, charge-based jump power, animated faces, one-stair wave hazard, timer and top-3 leaderboard. |
| `v1.1` | Adds the trophy counter (🏆 pill in the top bar, increments on every win and is saved in `localStorage`). |
| `v1.2` | Adds the Upgrades shop: spend trophies on **Wave Shield** (extra life, 3 trophies) and **Super Spring** (higher/further jumps, Lv 1 = 3 / Lv 2 = 5 trophies). |
| `v1.3` | Adds the third upgrade, **Quick Spring** (3 levels, costs 2 / 4 / 6): faster charge-up, faster arch/flip hops and faster spring-back. |
| `v1.4` | House makeover: wooden stairs (grain, knots, nails, lighter treads) inside a wallpapered house with wainscoting, a curtained window, framed pictures and a wall clock. Rainbow sky stairs and clouds are gone; the stair recycling trick is unchanged. |
| `v2.0` | **Levels + new hazards.** 5 levels (30 → 84 stairs, rewards 1 → 5 trophies), level menu with locking/progress, **RETRY LEVEL** / **NEXT LEVEL ▶** choice after a win, and two new hazards to dodge: 🌪️ tornado (sweeps down from the stair above, then lingers) and 🔥 fire (sizzling stair then flames). Wave Shield now blocks any hazard. |
| `v2.1` | **Per-level themes.** Every level now has its own backdrop and stair wood: Cozy Stairwell (wallpaper + window), Long Hallway (doors + sconces), Candlelit Attic (rafters + round night window + bare bulb + crates), Creaky Cellar (stone bricks + barred window + jar shelf), Grand Staircase (crimson/gold damask + chandelier + arched window + carpet runner). |
| `v3.9` | **Slinky Shop (second shop, paid with ⭐ stars).** 17 slinkies to buy/equip (Tiny = much faster, Giant/Titan = much longer jumps, plus Mini, Bouncy, Slime, Speedy, Long, Ghost, Ninja, Golden, Rainbow, Lava, Ice, Cosmic, Void). Each has its own size (drawn coil), speed (charge + flips) and reach (jump distance), colours and face scale. Shop now has two tabs (Upgrades / Slinky Shop); open the Slinky Shop from the card's 🐍 Slinkies button, the tab, or by tapping the ⭐ pill. Owned/selected slinkies are saved (`slinkyStairs.slinkies.v1`) and are not reset by rebirth. |
| `v3.8` | **⭐ Star counter + one star every 3rd stair.** A new ⭐ pill in the top bar counts every star you collect (saved all-time in `localStorage`). Stars are now placed deterministically — exactly one on every 3rd stair (never two on one stair, never on every stair, none on the start/goal stair) — and collecting one adds to the ⭐ counter instead of inflating the step count. Also rewrote the stair recycler as a sliding window of 18 consecutive stair numbers around the player, fixing a bug where recycled steps could stack on the same slot with duplicate numbers (and where off-screen stars got deleted). |
| `v3.7` | **Locked camera.** The camera no longer lags behind with a capped follow speed — every frame the whole world is shifted by exactly the slinky's movement, pinning its centre to the middle of the screen (480, 285). Even with Quick Spring Lv 10 + Super Spring Lv 10 (8-stair hops) the slinky and its arch stay on screen, and the staircase scrolls at the slinky's exact speed. |
| `v3.6` | **World 2 makeover + new upgrades.** World 2 levels now have five brand-new maps (Tower Climb, Library Ascent, Observatory Steps, Crystal Cavern, Cloudtop Palace) with their own backdrops and stair wood, and longer climbs (40 / 56 / 72 / 90 / 110 stairs) paying more (4–12 trophies). Upgrades carry over between worlds (only a rebirth resets them). New upgrades: 💰 **Tip Jar** (+1 trophy per win per level, before the multiplier) and 🕰️ **Slow-Mo Clock** (hazards & boss attacks 8% slower per level), and 🛡️ **Wave Shield** now has 3 levels (up to 3 shields per run). |
| `v3.5` | **MAX REBIRTH button + trophies saved again.** A second button beside REBIRTH jumps straight to the highest rebirth count your total trophies allow (tap twice to confirm; the button shows how many rebirths it will do and the multiplier you'll reach). The spendable trophy count is saved between loads again — the v3.4 "reset on load" change was removed. |
| `v3.4` | **10-level upgrades + session trophy count.** Super Spring and Quick Spring now have **10 levels each, costing 2 more trophies per level** (Super Spring 3→21, Quick Spring 2→20), with their effects scaling smoothly to Lv 10 (up to 8 stairs down / 5 up; instant charge and ~4.6× faster hops). The spendable trophy count was made to reset on every load — **this was reverted in v3.5, so trophies are saved again.** |
| `v3.3` | **Linear rebirth multiplier.** Trophy rewards now go ×1 → ×2 → ×3 → ×4 → ×5 → ... (+1 per rebirth, forever) instead of doubling (×2, ×4, ×8, ...). Also removed the 12-rebirth load cap so high rebirth counts load exactly as saved. Existing saves keep their rebirth count and simply get the new multiplier. |
| `v3.2` | **Per-level leaderboards** (each of the 12 levels has its own top-3 board, its own "Best:" pill and a ⏱ best time on its level-menu row) and the **World 2 boss gate is now shown clearly**: the menu row displays "needs 5 rebirths (N/5) + 30 total trophies (M/30)" and the fight stays locked until you have all 5 rebirths (plus 30 total trophies and World 2 open). |
| `v3.1` | **World 2 · Upstairs + a second boss.** Beat the World 1 boss 3 times to open World 2 (tabs in the Level menu): the same house at dusk, but you climb **up** the stairs (new controls) with faster hazards and bigger rewards. World 2 ends with **Boss: Storm Summit** (unlock: World 2 open + 5 rebirths + 30 total trophies; longer/faster fight, 25 trophies × multiplier). World 1 boss wins are tracked in the menu ("beaten 0/3 for World 2"). |
| `v3.0` | **Rebirth + Boss level.** Rebirth panel in the Level menu: earn 10 total trophies (then 20, 30, ...) to reset trophies/upgrades/levels and double all trophy rewards (×2, ×4, ×8, ...). Rebirth unlocks the **Boss: Storm Staircase** — a storm-cloud boss (wave + tornado + fire) throws water, fire and tornado projectiles at your sky ship, which you fly with arrows/WASD or by dragging, surviving until its STORM POWER bar empties for 10 trophies × multiplier. |

## Tuning cheat sheet

All gameplay values live near the top of the `<script>` block in `index.html`:

- `STEP_W`, `STEP_H` – stair size
- `STAR_GAP` – a star appears on every Nth stair (3 = one star every 3 stairs); `starAllowedOnIndex` / `maybeSpawnStarOnStep` / `seedStars` place them; `STAR_KEY` stores the ⭐ tally
- `SKINS` – the Slinky Shop list (cost in ⭐, `size`, `speed`, `reach`, colours); `slinkyH()` = `SLINKY_H * size`; `MAX_HOP_DOWN`/`MAX_HOP_UP` cap hop distance; `SKIN_KEY` = `slinkyStairs.slinkies.v1`
- `CAM_TARGET_X`, `CAM_TARGET_Y` – the screen point the slinky is locked to every frame (480, 285 — exact lock, no smoothing, so the world scrolls at the slinky's speed)
- `LEVELS` – each level's name, goal (stairs), trophy reward, hazards and speed rate
- `HAZARD_BASE` – spawn interval and warning time for wave / tornado / fire
- `WAVE_SPEED`, `WAVE_HOLD`, `WAVE_FADE`, `TORNADO_SPEED`, `TORNADO_HOLD`, `TORNADO_FADE`, `FIRE_SIZZLE`, `FIRE_BURN`, `FIRE_FADE` – hazard timing
- `SLINKY_H`, `NODE_COUNT` – slinky height / number of coil rings
- `CHARGE_RATE` – how fast holding builds jump power (~0.5 s to full)
- `WOOD_SETS` – wooden plank palettes per level theme (3 tones each) used for the recycled stairs
- `drawBackdrop()` – per-level background art selected by `LEVELS[i].theme`: World 1 uses `drawHouse`, `drawHallway`, `drawAttic`, `drawCellar`, `drawGrand`; World 2 uses `drawTower`, `drawLibrary`, `drawObservatory`, `drawCave`, `drawCloudtop`
- `chillRate(lv)` – Slow-Mo Clock factor (`1 − 0.08 × lv`) applied to hazard rate, boss projectile speed and boss throw gaps; `rewardFor(i)` adds the Tip Jar bonus before multiplying by `trophyMultiplier()`
- `UPGRADES` – shop items, their icons, descriptions, max levels and trophy costs
- `quickChargeMul(lv)`, `quickHopMul(lv)` – Quick Spring charge speed and hop-speed multipliers (levels 0–10)
- `springDownFactor(lv)`, `springUpFactor(lv)` – Super Spring jump-reach factors (levels 0–10)
- `UPGRADES[i].costs` – the trophy price of each upgrade level (2 more than the previous level)
- `BOSS_TIME`, `BOSS2_TIME`, `BOSS_REWARD`, `BOSS2_REWARD`, `rebirthNeed()` – boss fight lengths/rewards, and the total trophies needed for the next rebirth (10 × (rebirths + 1))
- `WORLD2_BOSS_WINS` (3), `WORLD2_BOSS_REBIRTHS` (5), `WORLD2_BOSS_TROPHIES` (30) – what it takes to open World 2 and its boss
- `LEVELS[i].up` – true for World 2 levels (goal above, hop up); `LEVELS[i].hardBoss` – the World 2 boss
- `trophyMultiplier()` – `rebirths + 1`, the reward multiplier applied to every level's payout (×1, ×2, ×3, ×4, ...)
- Jump count formula in `beginHop()` – `1 + Math.round(power * 1.9 * (1 + 0.55 * springLv))` stairs down
- `h1` in `beginHop()` – height of the arch (boosted by Super Spring)
- Spring constants in `tick()` – `heightV`/`leanV` lines control the squish and wobble
