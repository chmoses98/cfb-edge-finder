## CFB projection scorecard — last 7 days

Generated 2026-12-05T01:25:17Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53641 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 424 (54) | 4.409 | +0.704 | 3.041 | 77% | — |
| game_total | pf-cfb (challenger) | 54 (54) | 11.367 | -1.064 | 8.183 | 87% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 54 (54) | 11.119 | -0.689 | — | — |  |
| margin | pf-cfb (challenger) | 54 (54) | 12.448 | -0.952 | 9.281 | 74% | — |
| margin | script-engine-scoring-baseline (incumbent) | 54 (54) | 12.820 | -0.569 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 97 (53) | 7.852 | +1.639 | 5.521 | 81% | — |
| passing_yards | pf-cfb (challenger) | 97 (53) | 68.723 | +3.097 | 48.210 | 84% | — |
| receiving_yards | pf-cfb (challenger) | 907 (54) | 18.448 | +1.756 | 12.070 | 80% | — |
| receptions | pf-cfb (challenger) | 907 (54) | 1.311 | +0.205 | 0.857 | 82% | — |
| rushing_yards | pf-cfb (challenger) | 424 (54) | 26.558 | +4.851 | 17.725 | 80% | — |
| team_points | pf-cfb (challenger) | 108 (54) | 8.984 | -0.532 | 6.284 | 78% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 108 (54) | 9.043 | -0.343 | — | — |  |

**Drift checks**

- carries: **ALERT** — bias +0.704 (95% CI +0.302..+1.180) exceeds 5% of the mean
- game_total: **INSUFFICIENT** — 54 settled forecasts (< 100)
- margin: **INSUFFICIENT** — 54 settled forecasts (< 100)
- passing_attempts: **INSUFFICIENT** — 97 settled forecasts (< 100)
- passing_yards: **INSUFFICIENT** — 97 settled forecasts (< 100)
- receiving_yards: **OK** — within expectations
- receptions: **ALERT** — bias +0.205 (95% CI +0.083..+0.333) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +4.851 (95% CI +2.122..+7.624) exceeds 5% of the mean
- team_points: **OK** — within expectations
