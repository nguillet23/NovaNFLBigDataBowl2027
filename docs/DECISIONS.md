# Decisions

One line per major choice: `YYYY-MM-DD: <decision>, because <reason>`

- 2026-12-01: Dataset = NFL Big Data Bowl 2027 (Kaggle; Combine + in-game tracking for 510 players drafted 2023-25), because the team wants a sports project and it has enough data for a neural network. Problem/model still undecided.
- 2026-12-01: Model family = neural network (not necessarily a CNN), because the data is tracking time series and tables, not images.
- 2026-12-06: Problem = "Can Combine data (incl. raw drill tracking) predict NFL success beyond draft slot?", because the team wants Combine -> NFL success and drill tracking (56 drill types, all 510 players) gives a real reason for a neural net.
- 2026-12-06: Main target = snaps per season (on-field-quality metric from player_play for one position group as stretch), because raw career totals mostly measure draft year (median snaps 504/341/123 for 2023/24/25) and Pro Bowl/All-Pro has only 12 positives.
- 2026-12-06: Report results with and without draft pick as an input, because draft slot drives playing time on its own (teams play high picks).
- 2026-12-06: Split = random 20% test (stratified by draft year x position) + 5-fold CV on the rest, because 2025 has only 1 season of data (noisiest target) and the course uses 80/20.
- 2026-12-06: Snaps per season excludes special teams snaps, because those mostly mark backup roles.
- 2026-12-06: Starter = 8+ games started per season (21.6% positive), because that is half a season.
- 2026-12-06: Metrics = MAE, RMSE, Spearman (snaps); ROC-AUC, precision/recall/F1 (starter), because MAE/RMSE/confusion matrix are the course's L2 metrics, MAPE breaks on 0-snap players, and accuracy is misleading at 22% positives.
- 2026-12-06: PRD leaves out due date, report format and team roles, because the team doesn't need them in the PRD.
- 2026-12-06: The player_play quality target is now optional, because the main targets already cover the question and time is limited.
