# Slinky Stairs

A tiny, single-file 2D browser game: bounce a springy cartoon slinky down the
stairs, reach the trophy, and beat your best time.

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
| **BOING! / Play Again** button (or any key after a run ends) | Start a new run |

Hold longer = more power = a higher, longer jump (1–3 stairs down, 1–2 stairs up).

## Gameplay

- **House theme** – the game is set inside a house: striped wallpaper, wooden
  wainscoting and baseboard, a curtained window with a peek of sky, framed
  pictures and a wall clock. The stairs are wooden planks with grain, knots,
  nailed nosings and a lighter tread edge. The same fixed pool of stairs is
  recycled as it leaves the screen, so the wooden staircase still looks endless.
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
- **Wave hazard** – every ~10 seconds a wave climbs one stair below you. It only
  splashes the stair you were standing on, so climb one stair back (Arrow Left)
  or hop away to dodge it.
- **Goal** – reach 30 stairs to win the trophy.
- **Timer + personal leaderboard** – a live timer runs in the top bar; winning
  runs are added to your personal top-3 leaderboard, saved in the browser's
  `localStorage` (`slinkyStairs.leaderboard.v1`). The board is per browser/origin.
- **Trophy counter** – the 🏆 pill in the top bar counts every win. It goes up by
  one each time you reach the goal (the win card also shows the total) and is
  saved in `localStorage` (`slinkyStairs.trophies.v1`), so it carries across
  sessions. Losing a run does not add a trophy.
- **Upgrades shop** – click **🛠️ Upgrades** (top bar during a run, or the
  Upgrades button on the start / win / game-over card) to open the shop. Spend
  trophies on upgrades; opening the shop pauses a run (the timer pauses too).
  Owned upgrades are saved in `localStorage` (`slinkyStairs.upgrades.v1`).

### Upgrades

| Upgrade | Cost (trophies) | What it does |
| --- | --- | --- |
| 🛡️ **Wave Shield** | 3 | Extra life: the first wave that hits you in a run pops the shield instead of ending the run. The 🏆 pill shows `🛡️ 1` while a shield is active. |
| ⚡ **Super Spring** | Lv 1: 3 · Lv 2: 5 | Higher, further jumps. Full-squish jumps reach 4 stairs down at Lv 1 and 5 at Lv 2 (up-stairs: up to 3), with a taller, longer arch. |
| 💨 **Quick Spring** | Lv 1: 2 · Lv 2: 4 · Lv 3: 6 | Springs and unsprings much faster: charge builds quicker (Lv 3 fills in ~0.11 s instead of ~0.5 s) and each arch/flip finishes sooner (Lv 3 is ~2.35× faster), plus the landing wobble settles faster. |
- **"Infinite" stairs** – a fixed pool of 18 stairs is recycled as it leaves the
  screen, so the staircase looks endless but is not actually infinite.

## Project layout

```
index.html    the whole game
README.md     this file
.gitignore    OS/editor junk
```

## Versions, branches and tags

The repo is set up so you can keep many versions side by side:

- **`main`** – the latest stable version (currently `v1.0`).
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

## Tuning cheat sheet

All gameplay values live near the top of the `<script>` block in `index.html`:

- `STEP_W`, `STEP_H` – stair size
- `GOAL_STEPS` – stairs needed to win (30)
- `SLINKY_H`, `NODE_COUNT` – slinky height / number of coil rings
- `CHARGE_RATE` – how fast holding builds jump power (~0.5 s to full)
- `WAVE_INTERVAL`, `WAVE_SPEED`, `WAVE_HOLD`, `WAVE_FADE` – wave timing
- `WOODS` – the three wooden plank palettes used for the recycled stairs
- `UPGRADES` – shop items, their icons, descriptions, max levels and trophy costs
- `QUICK_CHARGE_MUL`, `QUICK_HOP_MUL` – Quick Spring speed multipliers per level
- Jump count formula in `beginHop()` – `1 + Math.round(power * 1.9 * (1 + 0.55 * springLv))` stairs down
- `h1` in `beginHop()` – height of the arch (boosted by Super Spring)
- Spring constants in `tick()` – `heightV`/`leanV` lines control the squish and wobble
