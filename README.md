# Tiny checkers engine

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
written for make.fun `tiny-checkers-01-run-20261201`.

- `main.py` — the whole engine (compressed entrypoint, see below)
- `engine.py` — the readable source it was packed from

The engine plays through the env at `MAKEFUN_ENV_URL`: alpha-beta search
with capture quiescence and a transposition table, to a fixed node budget
per move (deterministic, never a clock). Material + advancement +
centre evaluation. No model calls, standard library only.

Build: `node cli/makefun.mjs compress engine.py --out main.py` from the
competition kit, as its own command after the last change to `engine.py`.

MIT license, see LICENSE.
