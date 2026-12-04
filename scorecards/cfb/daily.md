## CFB projection scorecard — last 7 days

Generated 2026-12-04T09:40:45Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 519 (66) | 4.444 | +0.604 | 3.086 | 76% | — |
| game_total | pf-cfb (challenger) | 66 (66) | 11.827 | -0.060 | 8.421 | 83% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 66 (66) | 11.603 | +0.191 | — | — |  |
| margin | pf-cfb (challenger) | 66 (66) | 11.868 | -0.868 | 8.841 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 66 (66) | 12.136 | -0.618 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 119 (65) | 7.661 | +1.332 | 5.414 | 80% | — |
| passing_yards | pf-cfb (challenger) | 119 (65) | 66.931 | +2.905 | 47.025 | 85% | — |
| receiving_yards | pf-cfb (challenger) | 1078 (66) | 18.524 | +1.233 | 12.252 | 81% | — |
| receptions | pf-cfb (challenger) | 1078 (66) | 1.299 | +0.159 | 0.856 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 519 (66) | 26.151 | +5.048 | 17.406 | 81% | — |
| team_points | pf-cfb (challenger) | 132 (66) | 8.975 | -0.030 | 6.209 | 82% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 132 (66) | 9.007 | +0.099 | — | — |  |

**Drift checks**

- carries: **ALERT** — bias +0.604 (95% CI +0.224..+1.005) exceeds 5% of the mean; CRPS 111% of historical holdout
- game_total: **INSUFFICIENT** — 66 settled forecasts (< 100)
- margin: **INSUFFICIENT** — 66 settled forecasts (< 100)
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **ALERT** — bias +0.159 (95% CI +0.035..+0.270) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +5.048 (95% CI +2.718..+7.330) exceeds 5% of the mean
- team_points: **OK** — within expectations
