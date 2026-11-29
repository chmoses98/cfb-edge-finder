## CFB projection scorecard — last 7 days

Generated 2026-11-29T00:02:49Z. Research only; nothing here is a betting signal.

Archived pregame forecasts: 52889 across 381 games. Settled: 21298 (void/DNP 162, stat corrections 0).

| Stat | Model | n (games) | MAE | Bias | CRPS | 80% range caught | vs incumbent (CRPS) |
|---|---|---|---|---|---|---|---|
| carries | pf-cfb (challenger) | 407 (52) | 4.162 | +0.851 | 2.836 | 80% | — |
| game_total | pf-cfb (challenger) | 52 (52) | 13.386 | +0.776 | 9.356 | 73% | — |
| game_total | script-engine-scoring-baseline (incumbent) | 52 (52) | 13.635 | +1.431 | — | — |  |
| margin | pf-cfb (challenger) | 52 (52) | 11.287 | -0.660 | 8.218 | 83% | — |
| margin | script-engine-scoring-baseline (incumbent) | 52 (52) | 11.675 | -0.433 | — | — |  |
| passing_attempts | pf-cfb (challenger) | 95 (52) | 7.761 | +2.574 | 5.450 | 76% | — |
| passing_yards | pf-cfb (challenger) | 95 (52) | 69.515 | +8.106 | 47.606 | 85% | — |
| receiving_yards | pf-cfb (challenger) | 837 (52) | 18.335 | +1.476 | 12.092 | 82% | — |
| receptions | pf-cfb (challenger) | 837 (52) | 1.241 | +0.214 | 0.817 | 83% | — |
| rushing_yards | pf-cfb (challenger) | 407 (52) | 24.034 | +6.635 | 15.631 | 85% | — |
| team_points | pf-cfb (challenger) | 104 (52) | 9.205 | +0.388 | 6.262 | 84% | — |
| team_points | script-engine-scoring-baseline (incumbent) | 104 (52) | 9.264 | +0.720 | — | — |  |

**Drift checks**

- carries: **ALERT** — bias +0.851 (95% CI +0.465..+1.295) exceeds 5% of the mean
- game_total: **INSUFFICIENT** — 52 settled forecasts (< 100)
- margin: **INSUFFICIENT** — 52 settled forecasts (< 100)
- passing_attempts: **INSUFFICIENT** — 95 settled forecasts (< 100)
- passing_yards: **INSUFFICIENT** — 95 settled forecasts (< 100)
- receiving_yards: **OK** — within expectations
- receptions: **ALERT** — bias +0.214 (95% CI +0.093..+0.326) exceeds 5% of the mean
- rushing_yards: **ALERT** — bias +6.635 (95% CI +4.231..+9.200) exceeds 5% of the mean
- team_points: **OK** — within expectations
