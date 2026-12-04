## CFB projection scorecard — last 28 days

Generated 2026-12-04T09:40:45Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2070 (262) | 4.192 | +0.296 | 2.910 | 77% | — |
| game_total | pf-cfb (challenger) | 262 (262) | 12.482 | +0.565 | 8.685 | 83% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 260 (260) | 12.520 | +0.750 | — | — |  |
| margin | pf-cfb (challenger) | 262 (262) | 12.564 | +2.729 | 9.046 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 260 (260) | 12.995 | +2.771 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 464 (256) | 7.166 | +0.931 | 5.122 | 83% | — |
| passing_yards | pf-cfb (challenger) | 464 (256) | 62.446 | +8.090 | 44.425 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4328 (262) | 18.109 | +1.099 | 12.044 | 82% | — |
| receptions | pf-cfb (challenger) | 4328 (262) | 1.283 | +0.082 | 0.856 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 2070 (262) | 25.994 | +1.635 | 17.680 | 80% | — |
| team_points | pf-cfb (challenger) | 524 (262) | 8.958 | +0.283 | 6.295 | 80% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 520 (260) | 9.142 | +0.375 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.729 (95% CI +0.912..+4.677) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.635 (95% CI +0.352..+2.836) exceeds 5% of the mean
- team_points: **OK** — within expectations
