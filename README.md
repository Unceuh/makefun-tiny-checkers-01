# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Unceuh/makefun-tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Unceuh/makefun-tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A clean-room checkers engine in at most 4,096 bytes of Python, written for
the make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` (3,344 bytes) is the whole engine: negamax with alpha-beta
pruning, PVS, aspiration windows, iterative deepening on a fixed 16,000
node budget (never a clock, so every trial replays move-for-move), a
transposition table, two killers + history move ordering, quiescence
through forced captures, and the house-calibrated piece-square evaluation.
It plays the house ladder through the env at `MAKEFUN_ENV_URL` and follows
English draughts in OpenSpiel's dialect: compulsory captures, multi-jumps,
crowning that ends the move.

Local practice trials (kit scorer): Elo 1180–1211 (mean ~1195 over 4
trials), think time ~190–220 s of the 360 s trial clock.

Standard library only. No model calls, no network beyond the env. Source
is `engine.py` (uncommitted); `main.py` is its `makefun compress` output.
