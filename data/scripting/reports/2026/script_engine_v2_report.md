# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 317; settled: 225. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 28 | 16 | 15/28 | 21/28 |
| AWAY_CONTROL_STRONG | 26 | 18 | 14/26 | 20/26 |
| HOME_CONTROL_MODERATE | 39 | 30 | 17/39 | 32/39 |
| HOME_CONTROL_STRONG | 37 | 29 | 17/37 | 24/37 |

## CLOSENESS

n = 49; |margin| <= 3: 0.2653; <= 7: 0.5306; <= 8: 0.5714

## Environment

* PACE HIGH: n = 25, direction held 0.76
* PACE LOW: n = 26, direction held 0.8462
* DEFENSIVE SUPPRESSION: n = 12, realized label 0.3333
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
