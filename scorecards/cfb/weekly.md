## CFB projection scorecard — last 28 days

Generated 2026-12-02T08:18:08Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53628 across 391 games. Settled: 23076 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 2112 (267) | 4.197 | +0.297 | 2.915 | 77% | — |
| game_total | pf-cfb (challenger) | 267 (267) | 12.520 | +0.423 | 8.697 | 84% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 265 (265) | 12.546 | +0.643 | — | — |  |
| margin | pf-cfb (challenger) | 267 (267) | 12.730 | +2.691 | 9.164 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 265 (265) | 13.119 | +2.802 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 473 (261) | 7.202 | +1.056 | 5.154 | 83% | — |
| passing_yards | pf-cfb (challenger) | 473 (261) | 62.940 | +8.882 | 44.738 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 4419 (267) | 18.169 | +1.114 | 12.075 | 82% | — |
| receptions | pf-cfb (challenger) | 4419 (267) | 1.285 | +0.086 | 0.856 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 2112 (267) | 26.039 | +1.712 | 17.700 | 80% | — |
| team_points | pf-cfb (challenger) | 534 (267) | 9.012 | +0.212 | 6.333 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 530 (265) | 9.178 | +0.322 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +2.691 (95% CI +0.752..+4.686) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **OK** — within expectations
- receiving_yards: **OK** — within expectations
- receptions: **OK** — within expectations
- rushing_yards: **ALERT** — bias +1.712 (95% CI +0.345..+2.966) exceeds 5% of the mean
- team_points: **OK** — within expectations
