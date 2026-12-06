# PRD: Advanced ML Final Project

**Working title:** Can Combine movement predict NFL success beyond draft slot?

## Assignment constraints

- Course: Advanced Machine Learning, final project (team project).
- Deliverable: an AI/ML model that solves a real problem using a real dataset.
- Must be free: free data and free tools only.
- Data: NFL Big Data Bowl 2027 (Kaggle) only; credit per competition rules.
- TODO: due date, report/presentation format, team member roles

## Problem

NFL teams spend first-round picks and millions of dollars based partly on the NFL Scouting Combine, but Combine numbers (40 time, vertical, etc.) are known to be weak predictors of NFL careers. Those numbers compress each drill into one stopwatch reading. The Big Data Bowl 2027 data adds 10 Hz player tracking of every Combine drill, which captures *how* a player moves (acceleration, change of direction, footwork), not just how fast he finishes.

Question: does a neural network that reads raw Combine drill tracking predict NFL success better than traditional Combine numbers, and does it add anything beyond where the player was drafted?

## Users

- **Scouts / front offices:** want to know which prospects' movement profiles translate to NFL playing time, especially those undervalued in the draft.
- **Our class (primary audience):** a clear experiment comparing a sequence neural net to tabular baselines on a small real dataset.

## Data

- 510 players, draft classes 2023 (160), 2024 (177), 2025 (173); WR, TE, OL, DL, LB, DB. 127 undrafted.
- `players.csv`: position, college, conference, draft round/pick.
- `combine_results.csv`: body measurements (complete), drill results (40/vertical/broad ~15% missing; three-cone/shuttle/bench ~60% missing), NFL Next Gen Stats scores.
- `combine_tracking.csv`: 10 Hz x/y/speed/acceleration/direction per drill attempt, 56 drill types (position-specific).
- `player_career_successes.csv`: career snaps (offense/defense/special teams), games active/started, Pro Bowl/All-Pro.
- `player_play.csv`: per-play outcomes for the stretch target (separation, pressure allowed, etc.).

## Target (what "NFL success" means)

- **Main:** snaps per season = (offensive + defensive snaps) / seasons since draft. TODO: confirm how many seasons the career data covers (does 2025 = 1 season?) and whether to include special teams snaps.
- **Secondary:** became a starter (games started per season above a threshold). TODO: pick threshold.
- **Stretch:** on-field quality for one position group from `player_play` (e.g. WR average separation, OL pressure rate allowed). TODO: pick position group.
- Not used: Pro Bowl/All-Pro (only 12 positives).

## Models

1. **Baselines:** draft pick only; linear/ridge regression on Combine numbers; gradient-boosted trees on Combine numbers.
2. **Tabular MLP** on Combine numbers + measurements (+ missing flags).
3. **Main model:** a sequence encoder (1D-CNN or GRU) over each drill attempt's tracking, pooled across a player's attempts, concatenated with the tabular features, then an MLP head.
4. Every model is run **with and without draft pick** as an input.

## Key flows

1. Load the raw CSVs from `DATA_DIR/raw/`, build a clean player table and drill-sequence tensors in `DATA_DIR/processed/`.
2. Train baselines and neural models with the same splits.
3. Evaluate on the held-out split; produce comparison tables and plots.
4. Interpret: which drills / moments matter (e.g. attention or ablation by drill type); list players the model rates far above/below their draft slot.

## Must-haves

- Reproducible pipeline: one command each for data prep, training, evaluation; fixed random seeds.
- Same train/validation/test split for every model. TODO: choose between (a) train 2023-24, test 2025 and (b) cross-validation stratified by draft year and position.
- Baselines in the results table next to the neural nets.
- Results reported with and without draft pick.
- Test set evaluated once, at the end; no tuning against it.

## Out of scope

- Data outside the Big Data Bowl 2027 files (nflverse, contracts, injuries, etc.).
- Using in-game tracking as model *input* (only `player_play` outcomes, for the stretch target).
- Predicting Pro Bowl/All-Pro.
- A deployed app or UI.

## Risks

- Small sample (510 players, split across positions): use a small network, dropout/weight decay, early stopping, cross-validation.
- Drills differ by position: encode drill type, or train per position group if data allows.
- Draft-year differences in career length: handled by the per-season target; check residuals by draft year.
- The neural net may not beat the baselines. That is still a valid finding and gets reported honestly.

## Acceptance criteria

- [ ] Clean player table and drill-sequence data built from raw files by a script
- [ ] All baselines and the drill-tracking neural net trained on identical splits
- [ ] Results table: metric (TODO: e.g. RMSE + Spearman rank correlation) for every model, with and without draft pick
- [ ] One interpretation figure (which drills/features matter)
- [ ] Final test-set numbers reported once, with the split documented
