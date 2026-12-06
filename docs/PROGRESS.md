# Progress

Newest entry first. A few lines each: what got done, what's next, any blockers.

## 2026-12-06

- Added `Designs/01_pipeline.svg` (end-to-end process) and `Designs/02_model_architecture.svg` (two-branch drill-tracking NN).
- Resolved PRD TODOs: seasons covered (regular season through 2025), ST snaps excluded, starter = 8+ starts/season, split = 20% test + 5-fold CV, metrics chosen from course L2 lecture. Dropped due date / format / roles from the PRD (not needed). PRD done.
- Chose problem: Combine (incl. drill tracking) -> NFL success, target snaps per season, results with and without draft pick. Logged in `docs/DECISIONS.md`.
- Drafted `docs/PRD.md`. Open TODOs: due date/roles, seasons covered by career data, starter threshold, stretch position group, split strategy, metrics.
- Next: team resolves PRD TODOs, then data prep script.

## 2026-12-01 (later)

- Looked at image datasets, then sports. Picked NFL Big Data Bowl 2027 (Kaggle). Joined the competition, logged in the Kaggle CLI, and downloaded the data to `DATA_DIR/raw/bdb2027/nfl-big-data-bowl-2027/` (9 CSVs, 2.3 GB).
- What's in the data: 510 players (2023-25 drafts; WR/DB/OL/DL/TE), Combine tracking at 10 Hz (~12 drill attempts each), career outcomes (only 12 Pro Bowl/All-Pro players, so 'predict stars' won't work; career totals need per-season scaling), ~115k plays / 314k player-play rows with outcomes (separation, pressure allowed, YAC...), ~22.7M in-game tracking frames.
- Switched from CNN to 'neural network' in general.
- Open decision for the team: (A) Combine -> NFL career (only ~510 examples), (B) play-level performance (~100k+ examples, e.g. WR separation or OL pressure allowed), or both. Then pick the position/outcome.
- Next: team picks A/B, then fill in `docs/PRD.md`.

## 2026-12-01

- Restarted the project: removed all code in `src/` and `scripts/`, cleared `DATA_DIR/processed/`, reset docs and CLAUDE.md. Raw data in `DATA_DIR/raw/` and the venv are kept.
- Next: choose the problem and dataset, then fill in `docs/PRD.md`.
