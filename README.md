# Dusk at the Jetty

![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/adhhart/makefun-fishing-game-20261213/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/adhhart/makefun-fishing-game-20261213/reward.svg)

An original sunset fishing game for the make.fun
["best fishing game" bounty](https://make.fun/bounty/best-fishing-game-20261213-1200).
One evening, one rod: how much is the day worth?

## Play

Open `game/index.html` in desktop Chrome — it plays fully offline, no build
step, no network requests, no assets. Everything is drawn on one canvas and
every sound is a WebAudio oscillator.

## How it plays

- **Aim** with the mouse (or ↑ / ↓), **hold** click or SPACE to charge the
  cast, **release** to throw. A dotted arc previews the flight; deeper casts
  reach richer, rarer fish.
- Fish shadows cruise under the surface and get curious about your bait.
  Nibbles ripple the bobber; a real bite dives it and flashes **!** —
  **strike** (click / SPACE) inside the window or lose the bait.
- **The fight:** hold to reel, release to breathe. Keep line tension in the
  green zone — pinned in the red snaps the line, slack lets the fish shake
  free, and surges test your timing. Land the fish at the jetty.
- Nine species from Mudskipper to the Legendary Moon Carp, each weighed and
  priced. Every catch is counted and written into the **day log**; the
  **bait shop** (keys 1–3) sells shrimp and glow lures that tempt rarities.
- The sun sets over three minutes. At nightfall the log shows what the day
  was worth: fish, coins, best catch, escapes and snapped lines.
- `P` pauses, `M` mutes, `R` starts another evening.

## Entry program

`main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the kit's vendored
`vendor/makefun-game.ts`. Screenshots in `screenshots/` are real headless
Chrome renders (`?shot=title|cast|fight|log&seed=7`, see `shots.json`).

MIT licensed — see `LICENSE`.
