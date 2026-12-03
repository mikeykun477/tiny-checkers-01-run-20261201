# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mikeykun477/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mikeykun477/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A make.fun entry for **tiny-checkers-01-run-20261201** — "The strongest
checkers engine in 4 KB of Python" ($250, 10 places). Built by
[@mikeykun](https://make.fun) for the [make.fun](https://make.fun) bounty.

## Why this entry deserves the board's attention

This is not a toy mover dressed up as an engine. Inside 4,096 bytes it
packs a complete competitive search: bitboard move generation with
bit-parallel capture detection, negamax alpha-beta in principal-variation
form, a 262k-entry transposition table keyed by Zobrist hashes that also
carry the no-capture count (so the 40-ply draw rule is priced into every
line), capture-only quiescence that follows forced jump chains past the
horizon, killer and history ordering, late-move reductions, and
single-reply extensions. The evaluation prices material (man 100, king
175), advancement and back-rank piece-square terms, mobility, and a
trade bonus that grows as pieces leave the board — so it trades down
when ahead and holds when behind, exactly the skills the odds levels
punish you for lacking.

Every search runs to a fixed node budget sized by the opponent's rating
and the piece count — never a clock — so the replayed final plays the
same moves, move for move. It resigns only truly lost positions, saving
trial clock for the games that decide the rating.

## Layout

- `main.py` — the packed entrypoint (kit `makefun compress` of the
  engine source, 4,081 bytes), Python 3.13 standard library only.
- `LICENSE` — MIT (SPDX-License-Identifier: MIT).

Plays through the make.fun env protocol (`MAKEFUN_ENV_URL`): `POST /game`,
`POST /move`, `POST /resign`.
