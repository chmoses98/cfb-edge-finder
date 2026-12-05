# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 322; settled: 231. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 30 | 17 | 15/30 | 23/30 |
| AWAY_CONTROL_STRONG | 26 | 18 | 14/26 | 20/26 |
| HOME_CONTROL_MODERATE | 42 | 32 | 19/42 | 35/42 |
| HOME_CONTROL_STRONG | 37 | 29 | 17/37 | 24/37 |

## CLOSENESS

n = 50; |margin| <= 3: 0.28; <= 7: 0.54; <= 8: 0.58

## Environment

* PACE HIGH: n = 27, direction held 0.7778
* PACE LOW: n = 27, direction held 0.8519
* DEFENSIVE SUPPRESSION: n = 12, realized label 0.3333
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
