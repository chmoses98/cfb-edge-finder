## CFB projection scorecard — last 28 days

Generated 2026-12-05T01:25:17Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53641 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2048 (259) | 4.198 | +0.296 | 2.913 | 77% | — |
| game_total | pf-cfb (challenger) | 259 (259) | 12.434 | +0.570 | 8.665 | 83% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 257 (257) | 12.506 | +0.767 | — | — |  |
| margin | pf-cfb (challenger) | 259 (259) | 12.598 | +2.856 | 9.074 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 257 (257) | 13.022 | +2.928 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 458 (253) | 7.182 | +0.960 | 5.132 | 83% | — |
| passing_yards | pf-cfb (challenger) | 458 (253) | 62.324 | +8.592 | 44.412 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4279 (259) | 18.105 | +1.187 | 12.032 | 82% | — |
| receptions | pf-cfb (challenger) | 4279 (259) | 1.281 | +0.090 | 0.854 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 2048 (259) | 26.034 | +1.675 | 17.694 | 79% | — |
| team_points | pf-cfb (challenger) | 518 (259) | 8.966 | +0.285 | 6.300 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 514 (257) | 9.168 | +0.384 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.856 (95% CI +1.040..+4.777) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **ALERT** — bias +1.187 (95% CI +0.402..+1.924) exceeds 5% of the mean
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.675 (95% CI +0.327..+3.012) exceeds 5% of the mean
- team_points: **OK** — within expectations
