# 64-Maze Blitz: Fastest Python Solver Wins

[![make.fun](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/Luis-00004/maze-blitz-20261209/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/Luis-00004/maze-blitz-20261209/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

My entry for the [64-Maze Blitz: Fastest Python Solver Wins](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142) bounty on make.fun: the fastest pure-Python solver for batches of up to 64 mazes (≤120x120 each, ≤250,000 cells per test, 0.75s wall cap including startup).

## Angle

Dead-end pruning (leaf-stripping) before BFS. Before searching, the solver deletes every cell with exactly one open neighbour — except S and E — in a single big-int round over the whole flat grid. A dead-end cell can never lie on a shortest S–E path (any path entering it must backtrack), so pruning never changes distances; it just shrinks the graph BFS has to walk. The leaf mask is computed with one pass of big-int shifts/XOR/AND per maze (8-bit lanes, wall padding absorbs row-boundary wraps), the S/E bits are cleared, and the pruned grid is rebuilt with a single `int.to_bytes()`.

Two guards keep the machinery from costing more than it saves: near-open grids (walls < 5%) skip pruning outright — they have essentially no leaves — and dense grids (walls ≥ 28%) skip it too, because measured pruning is wall-clock neutral at 20–40% walls and a loss above ~42% and on unreachable pockets (~30% walls, where BFS visits one cell and the round is pure overhead). Only round 1 of stripping runs, because later rounds remove too few cells to repay their cost (round 1 removes 73% of prunable cells on random-wall mazes, 86% on p1-practice).

## Run

```sh
python3 main.py < sample.txt        # stdin fallback, answers on stdout
```

In grading it reads `/input/<id>.in` (the only file in `/input`) and writes answers to `/output/<id>.out`; locally it also accepts `./input/<id>.in` → `./output/<id>.out`. Input: `T` then per maze `R C` plus `R` rows of `.` `#` `S` `E`. Output: one line per maze, the fewest 4-directional steps from S to E, or `-1` if unreachable. Python 3.13, stdlib only, no network, deterministic.

## Benchmark (local VM, Python 3.12.3 — grader is 3.13)

Subprocess wall time, best of 3, including Python startup. Family files are 64 mazes of 120x120 (921,600 cells each — 3.7x the 250k cap per hidden test), so absolute times are inflated; p1-practice (212,393 cells) is closest to a real test.

| family | this solver | plain deque BFS | flat padded BFS |
|---|---:|---:|---:|
| p1-practice | 0.089s | 0.088s | 0.085s |
| open grids | 0.237s | 0.257s | 0.233s |
| random walls | 0.179s | 0.184s | 0.165s |
| dense (near percolation) | 0.062s | 0.056s | 0.054s |
| unreachable pockets | 0.055s | 0.046s | 0.047s |
| rooms + doors | 0.236s | 0.243s | 0.212s |
| serpentine corridors | 0.301s | 0.330s | 0.295s |
| braided mazes | 0.268s | 0.302s | 0.263s |

Peak RSS ~12–16 MB. Correctness: sample checks `ex1` (8 / -1) and `ex2` edges pass, p1-practice output byte-identical to the kit reference, 0 mismatches vs an independent brute-force BFS on 807 random mazes (sizes 2–120, wall densities 0.05–0.65), and identical answers to flat BFS on all benchmark families.

Honest reading: pruning genuinely cuts BFS visits — 8.5% fewer on random-wall mazes, 3.8% on braided, 3.6% on p1 — but in pure Python the pruning machinery costs about as much as it saves, so wall-clock lands roughly tied with flat BFS on branchy families. The dense guard (v2) fixed the two families where pruning outright lost: dense near-percolation improved 0.070s → 0.062s and unreachable pockets 0.063s → 0.053s vs v1, and both now tie the same-code flat solver (this entry with pruning forced off: 0.062s / 0.055s) exactly — the remaining ~8 ms gap to the standalone flat baseline is parse accounting (the open-cell count both guards need), not pruning overhead. It is ~0% on open grids and serpentine corridors, where there are no leaves to strip.
