# CLAUDE.md

Guidance for Claude Code when working in **Advanced ML Final Project**.

## What this is

Advanced Machine Learning final project (team project): an ML model that solves a real problem using a real, free dataset. Project restarted 2026-12-01. Dataset: NFL Big Data Bowl 2027 (Kaggle). Model: a neural network; exact problem TODO (see `docs/PROGRESS.md`).

Full requirements: `docs/PRD.md`. Architecture: `docs/ARCHITECTURE.md`.

## Stack

- Language: Python 3.13 (x64 build running under emulation on a Windows ARM / Snapdragon laptop)
- Env/package manager: uv; venv lives OUTSIDE OneDrive at `C:\Users\nncg7\.venvs\nfl-contracts` (OneDrive would sync thousands of package files)
- **Always set `POLARS_SKIP_CPU_CHECK=1`** when using polars: its CPU check crashes ("unknown feature flag: 'sse3'") on this ARM laptop
- TODO: libraries

## Commands

- Setup: `uv venv --python 3.13 ~/.venvs/nfl-contracts` then `uv pip install --python ~/.venvs/nfl-contracts/Scripts/python.exe -r requirements.txt`
- Run: TODO
- Test: TODO (e.g. `pytest tests/`)

## Data location

- Data is NOT in the repo. It lives in `DATA_DIR` (set in `.env`; default `~/nfl-data`), outside OneDrive.
- `DATA_DIR/raw/` = untouched downloads (nflverse parquet files + `manifest.json`; Big Data Bowl 2027 CSVs in `raw/bdb2027/nfl-big-data-bowl-2027/`, downloaded with `kaggle competitions download nfl-big-data-bowl-2027` after `kaggle auth login`); `DATA_DIR/processed/` = our cleaned tables (currently empty).
- Never hard-code paths; read them from config.

## Conventions

- Source code lives in `src/`; tests mirror it in `tests/`.
- Helper/one-off scripts go in `scripts/`.
- Secrets go in `.env` (never committed); list required names in `.env.example`.

## Don't touch

- `.env` (real secrets; never read or commit it)
- `DATA_DIR/raw/`: read-only; never edit downloaded data by hand
- No paid data sources or paid APIs; credit data sources per their licenses
- Once a test set is evaluated, never tune against it

## Workflow

- Start a session by reading `docs/PROGRESS.md` and `docs/TASKS.md`.
- Log major choices in `docs/DECISIONS.md` (one line, with the reason).
- End a session by adding a short entry to `docs/PROGRESS.md`.
