# Tiny Checkers — 4 KB Bitboard Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/trangiaphatcty-a11y/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/trangiaphatcty-a11y/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Deterministic 8x8 English draughts engine in pure Python 3.13 (`main.py` <= 4,096 B) built for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201). Uses 32-bit bitboards, precomputed 16-bit half-board DP evaluation tables, iterative deepening PVS, Checkers-safe Null-Move Pruning, capture-safe RFP/Futility, LMR, and a transposition table.

Run: `python3 -P -s main.py`
