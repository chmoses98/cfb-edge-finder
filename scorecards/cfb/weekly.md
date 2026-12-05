## CFB projection scorecard — last 28 days

Generated 2026-12-05T20:58:12Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53749 across 391 games. Settled: 23116 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 1828 (230) | 4.254 | +0.283 | 2.954 | 77% | — |
| game_total | pf-cfb (challenger) | 235 (235) | 12.206 | +1.186 | 8.499 | 84% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 233 (233) | 12.140 | +1.487 | — | — |  |
| margin | pf-cfb (challenger) | 235 (235) | 12.247 | +1.914 | 8.774 | 79% | — |
| margin | script-engine-scoring-baseline (incumbent) | 233 (233) | 12.664 | +1.816 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 408 (227) | 7.163 | +1.305 | 5.138 | 83% | — |
| passing_yards | pf-cfb (challenger) | 408 (227) | 63.459 | +10.693 | 44.952 | 87% | — |
| receiving_yards | pf-cfb (challenger) | 3783 (230) | 18.097 | +1.468 | 11.991 | 82% | — |
| receptions | pf-cfb (challenger) | 3783 (230) | 1.277 | +0.114 | 0.850 | 81% | — |
| rushing_yards | pf-cfb (challenger) | 1828 (230) | 26.303 | +1.663 | 17.858 | 79% | — |
| team_points | pf-cfb (challenger) | 470 (235) | 8.786 | +0.593 | 6.146 | 82% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 466 (233) | 8.932 | +0.744 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **ALERT** — bias +1.914 (95% CI +0.070..+3.921) exceeds 5% of the mean
- passing_attempts: **OK** — within expectations
- passing_yards: **ALERT** — bias +10.693 (95% CI +2.013..+18.679) exceeds 5% of the mean
- receiving_yards: **ALERT** — bias +1.468 (95% CI +0.704..+2.209) exceeds 5% of the mean
- receptions: **ALERT** — bias +0.114 (95% CI +0.066..+0.169) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +1.663 (95% CI +0.175..+2.990) exceeds 5% of the mean
- team_points: **OK** — within expectations
