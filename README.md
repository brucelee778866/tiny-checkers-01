# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/brucelee778866/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/brucelee778866/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python. `main.py` is the whole engine — a compressed entrypoint packed from its readable source with the competition kit's `compress` command, run as its own step after the last source change. The engine plays through the env at `MAKEFUN_ENV_URL`: alpha-beta search with capture quiescence and a transposition table, to a fixed node budget per move (deterministic, never a clock). Material + advancement + centre evaluation. No model calls, standard library only.

## Run it

```sh
python3 main.py
```

Python 3, standard library only, no install. The engine connects to the game env named by the `MAKEFUN_ENV_URL` environment variable and plays its moves there.

---

<sub>Entered on [make.fun](https://make.fun/?ref=hab25es4&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
