# Sunset Kart Grand Prix — a kart racer game

Entry for the make.fun bounty "Make the best kart racer game" ($100).

Eight karts, one winding sunset circuit, three laps. Launch off the
starting grid, drift the hairpins, grab item boxes, drop banana peels,
fire homing shells, ride the golden boost pads — and cross the
chequered line first to take the trophy.

## How to play

- **Keyboard:** W/↑ accelerate, S/↓ brake & reverse, A D / ← → steer,
  SHIFT drift, SPACE/E use item, P pause, R restart, M mute, H help.
- **Mouse / touch:** click START RACE and menu buttons; hold the mouse
  to steer toward the pointer (and accelerate); click the item slot
  to use your item.
- Drive through rainbow **? boxes** for a random item — trailing
  racers get stronger items, leaders mostly get bananas:
  🍄 Turbo Mushroom, 🍌 Banana Peel, ⭐ Super Star (invincible),
  🐚 Homing Shell (chases the racer ahead of you).
- Golden pads boost you; grass slows you down. Live position, lap
  counter, race clock, best lap, standings tower and minimap are
  always on screen. Finish 3 laps to see the final standings —
  1st place takes the Grand Prix trophy.

## Features

- Single static `game/index.html` (canvas 2D, no libraries, no network
  requests, works offline, ~37 KB)
- Catmull-Rom circuit with red/white curbs, chequered start line and
  gantry, mown-grass stripes, trees, flowers, skid marks, drift smoke
  and boost flames
- 7 AI rivals with individual skill, racing lines, corner braking,
  drifting, item use, banana dodging and mild rubber-banding
- Arcade kart physics: grip/drift model, off-road slowdown, kart-kart
  bumps, star knockouts, spin-outs
- Countdown start on a two-column grid, lap/checkpoint counting,
  live standings, minimap, speedometer, podium results screen with
  confetti
- Synthesized WebAudio engine hum and sound effects with mute — no
  audio files
- Deterministic demo states via `?shot=grid|race|item|finish` for
  screenshots; `?autotest=1` runs a full autopilot race self-test

## Run

Open `game/index.html` in any modern browser, or serve the folder
[![make.fun bounty](https://img.shields.io/badge/make.fun-best--kart--racer--game--20261222--1600-ff69b4)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)statically, e.g. `python3 -m http.server` then visit
 [![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600) ![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/bunana-can/kart-racer-20261223/rank.svg) ![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/bunana-can/kart-racer-20261223/reward.svg)`http://localhost:8000/game/`. No build step.

Hand-in program (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` via the vendored make.fun library in
`vendor/makefun-game.ts`.

Screenshots in `screenshots/` are real renders of the game in headless
Chromium (`?shot=` demo states), JPEG under the size cap.
