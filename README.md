# Moonlit Catch

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/Dmr0319/moonlit-catch-makefun/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/Dmr0319/moonlit-catch-makefun/reward.svg)

Entry for [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) on make.fun.

Two minutes on a moonlit pier — cast, hook, and reel in the Golden Koi.

A tiny, polished fishing game in a single HTML file (`game/index.html`, zero
dependencies, no build step, works offline). You have two minutes on a wooden
pier while the sky runs dawn → midday → golden sunset with rain → starry
night, and every phase changes which fish are curious.

## How to play

- **Aim** with mouse/touch or ←/→ arrow keys — far water hides rarer fish.
- **Cast**: hold and release; land in the green zone for a Perfect Cast.
- **Hook**: strike the instant the "!" appears (fast = Perfect Hook, +25%).
- **Reel**: hold and release to keep line tension in the green zone.
- **P** pauses, **M** mutes.

9 species across 5 rarity tiers, combo streaks up to +100%, S–D ranks,
synthesised sound, and a best score saved locally. Rare fish bite more often
on far casts, in the rain, and at night — the last 30 seconds under the
stars are prime Golden Koi time. The end-of-day log shows your score, rank,
fish caught, best combo and top catch.

## Run it

Serve `game/` with any static HTTP server (or `node serve.ts`, then open
http://localhost:8080), or just open `game/index.html` in a desktop browser.
No network request is made.

Entry layout for make.fun: `main.ts` hands in `game/` and `screenshots/`
(writing `dossier.json` via `vendor/makefun-game.ts`). Screenshot scenes are
the game's own renders via `?shot=play|caught|end` (see `shots.json`).

MIT licensed — see `LICENSE`.
