# tiny-checkers-01-run-20261201

Checkers (English draughts) engine in **<= 4096 bytes of Python** for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Features
- Bitboard move generation (integer masks)
- Negamax alpha-beta with iterative deepening
- Transposition table with best-move storage
- Killer moves + history heuristic ordering
- Quiescence search on forced capture chains
- Packed payload: lzma + base85 with a tiny unpacker (allowed by the rules)

## Structure
- `main.py` — the entry, exactly what runs in the sandbox (Python 3.13, stdlib only)

Talks to the environment at `MAKEFUN_ENV_URL`.
