## CFB projection scorecard — last 28 days

Generated 2026-12-03T19:09:07Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2085 (264) | 4.194 | +0.305 | 2.912 | 77% | — |
| game_total | pf-cfb (challenger) | 264 (264) | 12.544 | +0.404 | 8.720 | 83% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 262 (262) | 12.568 | +0.600 | — | — |  |
| margin | pf-cfb (challenger) | 264 (264) | 12.689 | +2.663 | 9.132 | 78% | — |
| margin | script-engine-scoring-baseline (incumbent) | 262 (262) | 13.089 | +2.711 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 467 (258) | 7.210 | +0.987 | 5.152 | 84% | — |
| passing_yards | pf-cfb (challenger) | 467 (258) | 62.620 | +8.529 | 44.529 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4367 (264) | 18.144 | +1.085 | 12.065 | 82% | — |
| receptions | pf-cfb (challenger) | 4367 (264) | 1.285 | +0.082 | 0.856 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 2085 (264) | 26.052 | +1.667 | 17.719 | 79% | — |
| team_points | pf-cfb (challenger) | 528 (264) | 9.001 | +0.202 | 6.330 | 80% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 524 (262) | 9.168 | +0.301 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.663 (95% CI +0.759..+4.542) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.667 (95% CI +0.500..+2.874) exceeds 5% of the mean
- team_points: **OK** — within expectations
