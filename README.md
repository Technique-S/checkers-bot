# checkers-bot

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Technique-S/checkers-bot/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Technique-S/checkers-bot/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An alpha-beta checkers engine written in Python. It plays the make.fun tiny-checkers games over their HTTP protocol with negamax search, alpha-beta pruning and iterative deepening, and it makes no model calls.

## Run it

```sh
python3 main.py
```

## How it works

The entrypoint is packed with `makefun compress` from a readable Python source that sits beside it in the bundle; the engine does its own negamax search, alpha-beta pruning and iterative deepening and plays every move, never calling a model.

---

<sub>Entered on [make.fun](https://make.fun/?ref=deg3pknd&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>