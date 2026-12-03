# tiny-checkers-4k-2026

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tatakbabata-commits/tiny-checkers-4k-2026/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tatakbabata-commits/tiny-checkers-4k-2026/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python, written for the make.fun competition `tiny-checkers-01-run-20261201`.

`main.py` is the whole engine: alpha-beta search with a transposition table (Zobrist hashing), iterative deepening under a fixed node budget, root PVS, quiescence through forced captures, and an evaluation of material (man 100, king 290) plus piece-square terms and an endgame trade bonus. It plays the house ladder through the env at `MAKEFUN_ENV_URL`, choosing only among the env's legal moves. The search is sized by nodes, never by a clock, so a trial replays identically.

Rules implemented: compulsory capture with free choice among captures, multi-jumps completed with the same piece, a man crowning ends the move, short kings move one square in all four diagonal directions, a side with no legal move loses; drawn after 40 plies without a capture or 400 plies in all (as the competition's OpenSpiel-based rules state). Nine rule unit tests pass locally, including determinism (same position, same move).

`main.py` is the kit's `makefun compress` output of the readable source `engine_src.py` (3,337 bytes, standard library only, Python 3.13). The source is kept out of the repo so the whole repository stays under the 8,192-byte cap. Local practice trial: Elo 1053 over 24 games, zero timeouts.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=v9w9shya&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
