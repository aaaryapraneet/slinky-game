# AGENTS.md — Slinky Stairs

## Project
- The whole game is one self-contained file: `index.html` (HTML + CSS + JS + Canvas, ~4000 lines, ~198 KB). No build step, no package.json, no dependencies, no external assets — keep it that way.
- Docs: `README.md` (features, Levels/Upgrades tables, tuning cheat sheet, version history) and `DEPLOYING.md` (GitHub Pages). README is the user-facing source of truth; update it with every feature.
- Current release is **v3.7** (tag `v3.7`), live at https://aaaryapraneet.github.io/slinky-game/ (public repo `aaaryapraneet/slinky-game`, Pages = legacy build from `main` root + `.nojekyll`).

## Machine / tooling gotchas (Windows, PowerShell)
- `git` and `gh` are **not on the default PATH** in fresh shells. Start every shell command with:
  `$env:Path = "C:\Program Files\Git\cmd;" + $env:Path`
  `gh` is at `C:\Users\aarya\AppData\Local\Microsoft\WinGet\Packages\GitHub.cli_Microsoft.Winget.Source_8wekyb3d8bbwe\bin\gh.exe` (logged in as `aaaryapraneet`; git credentials go through gh).
- Node and real Python are **not installed**; there is no linter or test suite. Syntax check = load the page in the browser preview and read `tools.browser.console(level: "error")` (plus `powershell` brace-balance checks if you like).
- `git`/`gh` write progress to stderr, which PowerShell shows as red `NativeCommandError` text even on success — verify with `git log`/`git status`, not the colour.
- Building `gh release create --notes` from a PowerShell here-string: use a single-quoted here-string (`@' ... '@`) with no double quotes/backticks inside, or PowerShell mangles the text.

## Browser-testing gotchas (OpenCode in-app browser)
- Open the file with `tools.browser.tabs.open({ path: "index.html" })`; it loads at `oc-preview://<hash>/index.html` with its own localStorage (separate from the user's real browser, reset per tab).
- `tools.browser.reload` does **not** re-run the page (in-memory state survives). To truly reload after seeding localStorage, run in `evaluate`: `(setTimeout(() => location.reload(), 40), 'scheduled')` and wait ~1.2 s. Opening a fresh tab also picks up file edits.
- All game state lives inside one IIFE — only DOM + localStorage are reachable from `evaluate`. Scripted tests drive the DOM buttons (`.click()`) and send keys with `window.dispatchEvent(new KeyboardEvent("keydown"|"keyup", { code: "Space"|"ArrowLeft"|..., bubbles: true }))`; use in-page `await new Promise(r => setTimeout(r, ms))` for waits.
- The preview window is shorter than the game's 960x640 design, so overlay cards / shop / level menu scroll there — expected, not a bug.
- A `window.__dbg...` temporary hook has been used repeatedly to force boss-win states; always remove it and re-verify a clean load before committing.

## Code map (inside the single `<script>` in index.html)
- Canvas W=960, H=640. Stairs = fixed pool of 18 (`STEP_COUNT`), recycled by integer index (`recycleSteps`) so they look infinite; index increases down-right (`STEP_W=92`, `STEP_H=30`). Loop = `tick()` then `render()` on requestAnimationFrame; overlay/menus are DOM.
- `LEVELS` has 12 entries: indexes 0–5 = World 1 (5 stair levels + boss), 6–11 = World 2 (5 stair levels + boss). `STAIRS_PER_WORLD=5`, `WORLD2_START=6`, `WORLD1_BOSS_INDEX`, `WORLD2_BOSS_INDEX` live beside it. Locking: `levelLocked(i)` / `lockReason(i)`; World 1 boss needs `rebirths>=1`; World 2 needs `bossWins>=3` (`WORLD2_BOSS_WINS`); World 2 boss needs World 2 open + `rebirths>=5` (`WORLD2_BOSS_REBIRTHS`) + `lifetimeTrophies>=30` (`WORLD2_BOSS_TROPHIES`).
- **`goalDir`** (+1 World 1 = goal down, −1 World 2 = goal up via `L.up`) is the key fork: it sets start step (`placeSlinkyOnStart`), `goalIndex = start + goalDir*goalSteps`, progress (`maxStepIndex` vs `minStepIndex` in `landHop`), `recycleSteps` rules (keep the goal step, never build past `goalIndex`; W1 clamps `prevIndex>=0`) and the arrow-key mapping in `keydown`. Change all together if you add level types.
- **Camera is an exact lock, not a follow:** in `tick()` the order is `recycleSteps()` → `updateSlinkyNodes()` → shift steps/stars/particles/slinky/nodes/hazards by `slinkyCenter() − (CAM_TARGET_X=480, CAM_TARGET_Y=285)` → `updateHazards()`. This pins the slinky's centre to the middle of the screen every frame so the staircase scrolls at exactly the slinky's speed (needed for 8-stair hops at max Quick+Super Spring). Do not reintroduce proportional follow, clamp caps or per-mode camera branches — that made the slinky leave the screen. Vertical world re-basing is no longer needed in `recycleSteps`.
- Slinky is kinematic, not a physics sim: hold = charge (`CHARGE_RATE * quickChargeMul(quickLv)`), release = `beginHop(power)` (hop count from `springDownFactor` / `springUpFactor`, duration `/ quickHopMul`), `landHop()` scores & triggers `showWin()`. Visuals come from `slinky.nodes`, rebuilt each tick by `updateSlinkyNodes()`.
- Hazards are data-driven from `LEVELS[i].hazards` (`wave`/`tornado`/`fire`) with timings in `HAZARD_BASE`; each hazard targets the stair the player stood on at spawn; hit = `currentStepIndex() === h.targetStep` while not mid-hop. Effective rate = `L.rate * chillRate(upgrades.chill)`. `shieldLeft` (from `upgrades.shield`, 1–3) absorbs hazard/boss hits.
- Boss levels: `bossActive` short-circuits `tick()` → `tickBoss()` and `render()` → storm sky / boss / ship in screen coords (`boss.hard` for the World 2 boss). Boss win increments `bossWins` only for the World 1 boss.
- Upgrades: `UPGRADES` array, `costs.length` = max level (shield 3 lv [3,5,7], spring 10 lv 3..21, quick 10 lv 2..20, tip 3 lv [4,6,8], chill 5 lv [5,7,9,11,13]). `loadUpgrades()` clamps levels to `costs.length`; rebirthing uses `emptyUpgrades()`; `rewardFor(i) = (LEVELS[i].reward + upgrades.tip) * trophyMultiplier()`.
- Rebirth math: `trophyMultiplier() = rebirths + 1` (LINEAR: ×2, ×3, ×4, … — deliberately not exponential), `rebirthNeed() = 10*(rebirths+1)`, `maxRebirthCount() = floor(lifetimeTrophies/10) − rebirths` (MAX REBIRTH button). Rebirth resets spendable trophies, upgrades, `worldUnlocked`, `levelIndex`; keeps `rebirths`, `lifetimeTrophies`, `bossWins`, leaderboards and boss access.
- Backdrops: `drawBackdrop()` switches on `LEVELS[i].theme` — World 1: `cozy` (`drawHouse`), `hallway`, `attic`, `cellar`, `grand`; World 2: `tower` (`drawTower`), `library`, `observatory`, `cave`, `cloudtop`; `storm` is boss-only (`drawStormSky`). Stair palettes are `WOOD_SETS[theme]` (fallback `cozy`) — a new stair theme needs an entry in both. `runner: true` draws the crimson carpet runner (`grand`, `cloudtop`).
- localStorage keys (keep saves backward compatible): `slinkyStairs.trophies.v1` (spendable balance — persists across loads, resets only on rebirth), `slinkyStairs.upgrades.v1`, `slinkyStairs.levels.v1` (`{unlocked:[w1,w2], selected}`), `slinkyStairs.rebirth.v1` (`{rebirths, lifetime, bossWins}`), `slinkyStairs.leaderboards.v2` (per-level top-3 `{ "0":[...], ... }`). `slinkyStairs.leaderboard.v1` is legacy/unused.

## Conventions
- Flat cartoon Canvas look (`#2b2b2b` outlines, emoji icons, DOM pill/card UI). Stay single-file, offline, dependency-free.
- The user is a 12-year-old player who asks for features in plain language; keep replies simple and mention the tuning constants they can ask to change.
- Release flow per feature: edit `index.html`, test, update `README.md` (feature tables, version-history row, "currently vX.Y" line), then `git add -A && git commit`, `git tag -a vX.Y -m "..."`, `git push origin main vX.Y`, `gh release create vX.Y --title "..." --notes ...`. Pages redeploys from `main` automatically.

## Fast verification recipe
1. Open `index.html` in the browser preview, check `tools.browser.console(level: "error")` is empty.
2. Screenshot for visual changes. For logic changes, seed state then real-reload, e.g. `localStorage.setItem("slinkyStairs.levels.v1", JSON.stringify({unlocked:[5,5], selected:9}))`, `slinkyStairs.rebirth.v1 = {"rebirths":5,"lifetime":200,"bossWins":3}`, `upgrades.v1`, `trophies.v1`, then trigger `location.reload()` via evaluate.
3. World 2 is unlocked when `bossWins >= 3`; World 2 stair levels are unlocked per-world in `worldUnlocked = [w1, w2]`.
