## CFB projection scorecard — season to date

Generated 2026-11-29T00:02:49Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 52889 across 381 games. Settled: 21298 (void/DNP 162, stat corrections 0).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2783 (352) | 4.130 | +0.279 | 2.874 | 78% | — |
| game_total | pf-cfb (challenger) | 352 (352) | 13.056 | +0.085 | 9.100 | 80% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 350 (350) | 13.226 | +0.270 | — | — |  |
| margin | pf-cfb (challenger) | 352 (352) | 12.579 | +1.979 | 8.970 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 350 (350) | 12.807 | +2.262 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 619 (346) | 7.276 | +0.865 | 5.179 | 83% | — |
| passing_yards | pf-cfb (challenger) | 619 (346) | 63.139 | +8.831 | 44.847 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 5843 (352) | 18.202 | +0.904 | 12.127 | 82% | — |
| receptions | pf-cfb (challenger) | 5843 (352) | 1.288 | +0.059 | 0.859 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 2783 (352) | 25.766 | +1.630 | 17.547 | 81% | — |
| team_points | pf-cfb (challenger) | 704 (352) | 9.091 | +0.043 | 6.395 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 700 (350) | 9.183 | +0.135 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +1.979 (95% CI +0.357..+3.734) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.630 (95% CI +0.474..+2.694) exceeds 5% of the mean
- team_points: **OK** — within expectations
