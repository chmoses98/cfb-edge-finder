## CFB projection scorecard — season to date

Generated 2026-12-02T08:18:08Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 3011 (381) | 4.177 | +0.261 | 2.908 | 77% | — |
| game_total | pf-cfb (challenger) | 381 (381) | 12.824 | +0.048 | 8.964 | 81% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 379 (379) | 12.969 | +0.222 | — | — |  |
| margin | pf-cfb (challenger) | 381 (381) | 12.528 | +1.963 | 8.972 | 78% | — |
| margin | script-engine-scoring-baseline (incumbent) | 379 (379) | 12.769 | +2.228 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 670 (374) | 7.265 | +0.663 | 5.181 | 83% | — |
| passing_yards | pf-cfb (challenger) | 670 (374) | 63.439 | +6.878 | 45.120 | 86% | — |
| receiving_yards | pf-cfb (challenger) | 6337 (381) | 18.231 | +0.863 | 12.158 | 82% | — |
| receptions | pf-cfb (challenger) | 6337 (381) | 1.294 | +0.059 | 0.864 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 3011 (381) | 25.924 | +1.610 | 17.666 | 80% | — |
| team_points | pf-cfb (challenger) | 762 (381) | 9.037 | +0.024 | 6.360 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 758 (379) | 9.135 | +0.111 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +1.963 (95% CI +0.421..+3.504) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **OK** — within expectations
- team_points: **OK** — within expectations
