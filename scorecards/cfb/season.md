## CFB projection scorecard — season to date

Generated 2026-12-06T00:34:49Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53766 across 391 games. Settled: 23132 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 3011 (381) | 4.177 | +0.261 | 2.908 | 77% | — |
| game_total | pf-cfb (challenger) | 388 (388) | 12.795 | +0.045 | 8.930 | 81% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 386 (386) | 12.907 | +0.265 | — | — |  |
| margin | pf-cfb (challenger) | 388 (388) | 12.499 | +1.962 | 8.941 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 386 (386) | 12.681 | +2.204 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 670 (374) | 7.265 | +0.663 | 5.181 | 83% | — |
| passing_yards | pf-cfb (challenger) | 670 (374) | 63.439 | +6.878 | 45.120 | 86% | — |
| receiving_yards | pf-cfb (challenger) | 6337 (381) | 18.231 | +0.863 | 12.158 | 82% | — |
| receptions | pf-cfb (challenger) | 6337 (381) | 1.294 | +0.059 | 0.864 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 3011 (381) | 25.924 | +1.610 | 17.666 | 80% | — |
| team_points | pf-cfb (challenger) | 776 (388) | 9.000 | +0.022 | 6.335 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 772 (386) | 9.080 | +0.132 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +1.962 (95% CI +0.323..+3.455) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **OK** — within expectations
- team_points: **OK** — within expectations
