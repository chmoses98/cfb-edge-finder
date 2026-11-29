## CFB projection scorecard — last 28 days

Generated 2026-11-29T00:02:49Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 52889 across 381 games. Settled: 21298 (void/DNP 162, stat corrections 0).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 1920 (243) | 4.117 | +0.329 | 2.859 | 77% | — |
| game_total | pf-cfb (challenger) | 243 (243) | 12.803 | +0.301 | 8.864 | 82% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 241 (241) | 12.848 | +0.554 | — | — |  |
| margin | pf-cfb (challenger) | 243 (243) | 12.825 | +2.855 | 9.166 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 241 (241) | 13.184 | +2.968 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 432 (238) | 7.279 | +1.307 | 5.199 | 82% | — |
| passing_yards | pf-cfb (challenger) | 432 (238) | 62.639 | +10.993 | 44.520 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4001 (243) | 18.214 | +1.001 | 12.119 | 82% | — |
| receptions | pf-cfb (challenger) | 4001 (243) | 1.279 | +0.078 | 0.853 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 1920 (243) | 25.835 | +1.720 | 17.550 | 80% | — |
| team_points | pf-cfb (challenger) | 486 (243) | 9.077 | +0.150 | 6.377 | 80% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 482 (241) | 9.230 | +0.277 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.855 (95% CI +0.780..+4.870) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **ALERT** — bias +10.993 (95% CI +2.909..+18.247) exceeds 5% of the mean
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.720 (95% CI +0.288..+3.245) exceeds 5% of the mean
- team_points: **OK** — within expectations
