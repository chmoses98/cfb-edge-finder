## CFB projection scorecard — last 28 days

Generated 2026-12-06T00:34:49Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 53766 across 391 games. Settled: 23132 (void/DNP 174, stat corrections 321).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 1686 (213) | 4.249 | +0.264 | 2.954 | 77% | — |
| game_total | pf-cfb (challenger) | 220 (220) | 12.313 | +1.144 | 8.541 | 84% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 218 (218) | 12.211 | +1.394 | — | — |  |
| margin | pf-cfb (challenger) | 220 (220) | 12.229 | +1.588 | 8.780 | 80% | — |
| margin | script-engine-scoring-baseline (incumbent) | 218 (218) | 12.500 | +1.353 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 383 (211) | 7.192 | +1.341 | 5.168 | 82% | — |
| passing_yards | pf-cfb (challenger) | 383 (211) | 64.643 | +11.071 | 45.722 | 86% | — |
| receiving_yards | pf-cfb (challenger) | 3522 (213) | 18.079 | +1.539 | 11.976 | 81% | — |
| receptions | pf-cfb (challenger) | 3522 (213) | 1.277 | +0.123 | 0.847 | 82% | — |
| rushing_yards | pf-cfb (challenger) | 1686 (213) | 26.459 | +1.461 | 17.958 | 80% | — |
| team_points | pf-cfb (challenger) | 440 (220) | 8.848 | +0.572 | 6.166 | 81% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 436 (218) | 8.948 | +0.699 | — | — |  |

**Drift checks**

- carries: **OK** — within expectations
- game_total: **OK** — within expectations
- margin: **OK** — within expectations
- passing_attempts: **ALERT** — bias +1.341 (95% CI +0.464..+2.273) exceeds 5% of the mean
- passing_yards: **ALERT** — bias +11.071 (95% CI +2.874..+19.837) exceeds 5% of the mean
- receiving_yards: **ALERT** — bias +1.539 (95% CI +0.706..+2.449) exceeds 5% of the mean
- receptions: **ALERT** — bias +0.123 (95% CI +0.065..+0.180) exceeds 5% of the mean
- rushing_yards: **OK** — within expectations
- team_points: **OK** — within expectations
