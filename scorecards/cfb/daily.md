## CFB projection scorecard — last 7 days

Generated 2026-11-29T20:27:58Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 52889 across 381 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 544 (69) | 4.456 | +0.641 | 3.086 | 77% | — |
| game_total | pf-cfb (challenger) | 69 (69) | 12.030 | -0.244 | 8.532 | 81% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 69 (69) | 11.790 | -0.048 | — | — |  |
| margin | pf-cfb (challenger) | 69 (69) | 11.738 | -0.692 | 8.704 | 78% | — |
| margin | script-engine-scoring-baseline (incumbent) | 69 (69) | 12.026 | -0.484 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 124 (68) | 7.533 | +1.112 | 5.347 | 80% | — |
| passing_yards | pf-cfb (challenger) | 124 (68) | 67.829 | +1.558 | 47.480 | 85% | — |
| receiving_yards | pf-cfb (challenger) | 1121 (69) | 18.604 | +1.191 | 12.315 | 81% | — |
| receptions | pf-cfb (challenger) | 1121 (69) | 1.300 | +0.161 | 0.859 | 82% | — |
| rushing_yards | pf-cfb (challenger) | 544 (69) | 26.201 | +5.022 | 17.397 | 81% | — |
| team_points | pf-cfb (challenger) | 138 (69) | 8.987 | -0.122 | 6.196 | 80% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 138 (69) | 9.031 | -0.020 | — | — |  |

**Drift checks**

- carries: **ALERT** — bias +0.641 (95% CI +0.269..+1.007) exceeds 5% of the mean; CRPS 111% of historical holdout
- game_total: **INSUFFICIENT** — 69 settled forecasts (< 100)
- margin: **INSUFFICIENT** — 69 settled forecasts (< 100)
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **ALERT** — bias +0.161 (95% CI +0.063..+0.267) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +5.022 (95% CI +2.772..+7.231) exceeds 5% of the mean
- team_points: **OK** — within expectations
