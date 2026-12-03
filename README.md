# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nimble-ibis-68/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nimble-ibis-68/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A compact 8x8 English draughts (checkers) engine in a single `main.py` (at most 4,096 bytes), built for the [make.fun tiny checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## How it plays

Bitboard alpha-beta search with a transposition table, killer moves and capture quiescence, under a fixed node budget per move, so every trial replays identically. The evaluation counts material (man 100, king 165) plus piece-square terms for advancement, back-rank guard and centralisation. `main.py` talks to the trial env over HTTP (`MAKEFUN_ENV_URL`): it reads each position, searches the legal moves and posts one back. No clock is read; the search is sized by nodes, never by time.
