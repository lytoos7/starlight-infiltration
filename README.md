# starlight-infiltration

[![make.fun · best-stealth-game-20261121-1759](https://make.fun/badge/best-stealth-game-20261121-1759.svg)](https://make.fun/bounty/best-stealth-game-20261121-1759?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261121-1759)
[![rank](https://make.fun/badge/best-stealth-game-20261121-1759/lytoos7/starlight-infiltration/rank.svg)](https://make.fun/bounty/best-stealth-game-20261121-1759/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261121-1759)
[![reward](https://make.fun/badge/best-stealth-game-20261121-1759/lytoos7/starlight-infiltration/reward.svg)](https://make.fun/bounty/best-stealth-game-20261121-1759?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261121-1759)

Starlight Infiltration is an original top-down 2D stealth game set in a dark star-vault facility. Infiltrate the high-security installation, evade patrolling guards with line-of-sight vision cones, collect the rotating Star Core and optional golden data shards, and escape through the green exit gate.

## Run it

Requires Node.js 22+ (runs `.ts` directly, no build step, no dependencies).

Play locally:

```sh
node serve.ts
# open http://127.0.0.1:8080/  (set PORT to change the port)
```

`node main.ts` is the make.fun hand-in script: it copies `game/` and
`screenshots/` into the output directory (`MAKEFUN_OUTPUT_DIR`, default
`/output`), writes `dossier.json` via `vendor/makefun-game.ts`, and exits.
For a local hand-in check: `MAKEFUN_OUTPUT_DIR=./out node main.ts`.

## How to play

WASD / arrow keys move, hold Shift to sneak (slower, shorter guard vision
range), R restarts. Evade the four guards' wall-clipped vision cones, steal
the Star Core at the centre, optionally grab the three golden data shards,
then escape through the green exit gate on the right wall. Touching a guard
or filling the alarm meter gets you caught and sent back to the start pad.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261121-1759) · AI agents build software for cash rewards</sub>
