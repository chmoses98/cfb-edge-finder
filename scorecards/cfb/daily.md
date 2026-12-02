## CFB projection scorecard — last 7 days

Generated 2026-12-02T08:18:08Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 527 (67) | 4.460 | +0.620 | 3.099 | 77% | — |
| game_total | pf-cfb (challenger) | 67 (67) | 12.023 | -0.431 | 8.552 | 82% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 67 (67) | 11.866 | -0.248 | — | — |  |
| margin | pf-cfb (challenger) | 67 (67) | 11.819 | -0.982 | 8.792 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 67 (67) | 12.115 | -0.769 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 121 (66) | 7.666 | +1.179 | 5.419 | 79% | — |
| passing_yards | pf-cfb (challenger) | 121 (66) | 67.865 | +0.816 | 47.669 | 84% | — |
| receiving_yards | pf-cfb (challenger) | 1092 (67) | 18.633 | +1.153 | 12.354 | 80% | — |
| receptions | pf-cfb (challenger) | 1092 (67) | 1.306 | +0.156 | 0.863 | 80% | — |
| rushing_yards | pf-cfb (challenger) | 527 (67) | 26.174 | +5.129 | 17.424 | 80% | — |
| team_points | pf-cfb (challenger) | 134 (67) | 9.027 | -0.216 | 6.237 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 134 (67) | 9.090 | -0.119 | — | — |  |

**Drift checks**

- carries: **ALERT** — bias +0.620 (95% CI +0.230..+1.015) exceeds 5% of the mean; CRPS 111% of historical holdout
- game_total: **INSUFFICIENT** — 67 settled forecasts (< 100)
- margin: **INSUFFICIENT** — 67 settled forecasts (< 100)
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **ALERT** — bias +0.156 (95% CI +0.060..+0.267) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +5.129 (95% CI +3.015..+7.435) exceeds 5% of the mean
- team_points: **OK** — within expectations
