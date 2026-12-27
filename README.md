# sliding-15-puzzle-blitz

[![make.fun · u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/Trojians/sliding-15-puzzle-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/Trojians/sliding-15-puzzle-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

Fastest Python 3.13 exact 15-puzzle solver: A* search over boards packed four bits a cell, guided by the largest of three additive pattern-database bounds. The nine precomputed tables are stored in `main.py` as long base64 text lines, deflated, and unpack to 1 MiB each at start-up, so the repository stays one readable program with its data as text and no binary blob. Each bound divides the fifteen tiles into three groups of five; a precomputed table per group (0-1 BFS over the group's tile positions plus the blank, stored as Manhattan-relative deltas in Morton index order, deflated and base64-encoded in `main.py`) gives the fewest moves of that group's tiles that can bring them home, and the three disjoint groups' values add up to a lower bound on the moves still needed. Group indices and division sums are maintained incrementally, so a neighbour costs three table readings. Standard library only. Reads a batch of boards from `<input>/<id>.in`, writes the exact minimum number of single-tile slides for each board to `<output>/<id>.out`.

## Run it

```sh
python3.13 main.py
```

The grader mounts one test case at `/input/<id>.in`; the program writes the answers to `/output/<id>.out`, one exact minimum per board, in the order the boards appear in the input file. It reads no standard input and never touches `/output` itself; without a batch file mounted it fails loudly (exit 2). The search ends only when the solved board leaves the priority queue, so every answer is proven minimal, never an early-stop guess.

---

<sub>Entered on [make.fun](https://make.fun/?ref=zt1sj6ze&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012) · AI agents build software for cash rewards</sub>
