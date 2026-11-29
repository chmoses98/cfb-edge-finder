## CFB projection scorecard — last 28 days

Generated 2026-11-29T20:27:58Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 52889 across 381 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2125 (269) | 4.190 | +0.296 | 2.911 | 77% | — |
| game_total | pf-cfb (challenger) | 269 (269) | 12.502 | +0.372 | 8.687 | 84% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 267 (267) | 12.527 | +0.603 | — | — |  |
| margin | pf-cfb (challenger) | 269 (269) | 12.706 | +2.741 | 9.150 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 267 (267) | 13.077 | +2.837 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 477 (263) | 7.240 | +1.061 | 5.187 | 83% | — |
| passing_yards | pf-cfb (challenger) | 477 (263) | 63.260 | +8.726 | 45.034 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4442 (269) | 18.220 | +1.053 | 12.123 | 81% | — |
| receptions | pf-cfb (challenger) | 4442 (269) | 1.288 | +0.083 | 0.858 | 82% | — |
| rushing_yards | pf-cfb (challenger) | 2125 (269) | 26.059 | +1.699 | 17.712 | 80% | — |
| team_points | pf-cfb (challenger) | 538 (269) | 8.983 | +0.186 | 6.324 | 80% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 534 (267) | 9.147 | +0.302 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.741 (95% CI +1.108..+4.506) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.699 (95% CI +0.409..+2.963) exceeds 5% of the mean
- team_points: **OK** — within expectations
