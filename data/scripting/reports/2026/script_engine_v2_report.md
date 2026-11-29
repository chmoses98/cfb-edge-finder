# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 317; settled: 216. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 28 | 16 | 15/28 | 21/28 |
| AWAY_CONTROL_STRONG | 23 | 16 | 12/23 | 18/23 |
| HOME_CONTROL_MODERATE | 36 | 29 | 17/36 | 29/36 |
| HOME_CONTROL_STRONG | 36 | 28 | 16/36 | 23/36 |

## CLOSENESS

n = 47; |margin| <= 3: 0.2766; <= 7: 0.5319; <= 8: 0.5745

## Environment

* PACE HIGH: n = 24, direction held 0.75
* PACE LOW: n = 26, direction held 0.8462
* DEFENSIVE SUPPRESSION: n = 11, realized label 0.3636
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
