# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xfreehome/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xfreehome/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python for the make.fun competition
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

`main.py` is the whole engine: alpha-beta search with a transposition
table, killer moves, history heuristic, capture quiescence, and
iterative deepening under a fixed node budget (12,000 nodes per move),
so play is fully deterministic — no clock, no randomness. It talks to
the trial env over HTTP (`MAKEFUN_ENV_URL`): `POST /game {}`, then
`POST /move {"game": n, "move": "c3d4"}` while it is our move, until
the env answers `{"status": "done"}`.

The engine source is stored zlib-compressed (base85) inside `main.py`
with a small unpacker; the compressed payload plus unpacker are the
whole 2,990 bytes of the file, inside the 4,096-byte cap. Python 3.13,
standard library only. It reads no other file.

Local practice trials (kit env server + official scorer):

- trial-0, 4,000 nodes/move: Elo 1170 (3W 16D 5L), clock 99.6s
- trial-1, 8,000 nodes/move: Elo 1194 (6W 9D 9L), clock 159.6s
- trial-2, 12,000 nodes/move: Elo 1234 (5W 14D 5L), clock 291.1s
- trial-3, 10,000 nodes/move: Elo 1259 (3W 18D 3L) — but clock ran
  out (360.6s), game 24 lost on time, so 10,000 is NOT safe
- trial-4, 7,000 nodes/move (final): Elo 1198 (5W 12D 7L),
  clock 152.8s, max 602 ms/move — safe margin vs the 360s trial clock

Move generation was cross-checked against the kit referee's
`legal_moves` on 416 real positions from practice trials: 0 mismatches.
Determinism verified: same moves in two fresh processes on 6 positions.
Vs random mover (in-process): 6 wins, 0 draws, 0 losses.

## License

MIT, see LICENSE.
