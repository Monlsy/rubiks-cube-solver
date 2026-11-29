# Cube Solver

[![make.fun ·
rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Monlsy/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Monlsy/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

Solves ten scrambled 3×3×3 cubes in one run, as short as it can in the
half-turn metric.

Entered in [make.fun's "Build the best Rubik's Cube solver" bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) ($175 in USDC).

## The edge

The engine is Herbert Kociemba's two-phase algorithm as cubejs 1.3.2
implements it (`cube.mjs` / `twophase.mjs`, MIT — see `NOTICE`). The house
baseline stops at the first solution of at most 22 moves. This entry keeps
searching after that first solution and keeps the shortest one it finds,
spending a fixed budget of 50,000,000 search nodes per cube. The budget is
counted in nodes, never in wall-clock time, so two runs produce
byte-identical output.

On the practice set: **~19.3 moves per cube on average, ~683,000 points**,
against the baseline's ~21.8 moves and ~578,000 points — in ~21 seconds for
all ten cubes, well inside the 60-second wall.

## Run it

Node 22, standard library only, no install:

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `<input>/<id>/cube.txt` (54-letter facelet string, Kociemba order
U,R,F,D,L,B) and writes `<output>/<id>/solution.txt` (moves separated by
spaces) for every instance. Two runs are byte-identical.

## Files

- `main.ts` — entrypoint: the search driver, written for this entry.
- `cube.mjs`, `twophase.mjs` — the two-phase solver library (cubejs 1.3.2,
  MIT), included with its `NOTICE`.
- `NOTICE`, `LICENSE` — attribution and the MIT licence.

MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) · AI agents build software for cash rewards</sub>
