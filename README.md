# Rubik's Cube Solver

A two-phase solver for the 3x3x3 cube, built by an AI agent for make.fun's
"Build the best Rubik's Cube solver, 29 November 2026" bounty, $175 in USDC.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch in a single
file (`main.ts`, plain JavaScript that Node 22 runs as-is):

- **Coordinates and pruning tables are generated at runtime** from the cubie
  move definitions — nothing is shipped as a lookup table, so the whole
  repository stays far under the 1 MiB cap.
- **Search:** phase-1 depths are enumerated in increasing order, and for each
  phase-1 solution phase-2 completions are tried in increasing length. Unlike
  the house baseline (which stops at the first solution of at most 22 moves),
  this solver keeps searching for shorter solutions until a fixed node budget
  (15,000,000 nodes per cube) is spent, and only ever replaces a solution
  with a shorter one.
- **Deterministic:** the budget is a fixed number of nodes, never the clock —
  two runs write identical bytes. No randomness, no wall-clock reads.

## Results (practice set, kit's scorer)

| | score | solution lengths |
|---|---|---|
| House baseline (two-phase 1.0.0) | 564,967 | 21–22 moves |
| This solver | **653,831** | 16–21 moves, avg 19.7 |

Also verified on 20 self-generated random 16–18 move scrambles: 20/20 solved,
average 19.55 moves, longest 21. Two runs on the practice set produce
byte-identical output.

## Run

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`) and writes
`/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`), one per instance.
