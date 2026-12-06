# Decisions

One line per major choice: `YYYY-MM-DD: <decision>, because <reason>`

- 2026-12-01: Dataset = NFL Big Data Bowl 2027 (Kaggle; Combine + in-game tracking for 510 players drafted 2023-25), because the team wants a sports project and it has enough data for a neural network. Problem/model still undecided.
- 2026-12-01: Model family = neural network (not necessarily a CNN), because the data is tracking time series and tables, not images.
- 2026-12-06: Problem = "Can Combine data (incl. raw drill tracking) predict NFL success beyond draft slot?", because the team wants Combine -> NFL success and drill tracking (56 drill types, all 510 players) gives a real reason for a neural net.
- 2026-12-06: Main target = snaps per season (on-field-quality metric from player_play for one position group as stretch), because raw career totals mostly measure draft year (median snaps 504/341/123 for 2023/24/25) and Pro Bowl/All-Pro has only 12 positives.
- 2026-12-06: Report results with and without draft pick as an input, because draft slot drives playing time on its own (teams play high picks).
