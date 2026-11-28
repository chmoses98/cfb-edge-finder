# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 305; settled: 187. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 22 | 12 | 10/22 | 16/22 |
| AWAY_CONTROL_STRONG | 20 | 14 | 10/20 | 15/20 |
| HOME_CONTROL_MODERATE | 33 | 26 | 14/33 | 26/33 |
| HOME_CONTROL_STRONG | 32 | 24 | 14/32 | 21/32 |

## CLOSENESS

n = 40; |margin| <= 3: 0.275; <= 7: 0.55; <= 8: 0.6

## Environment

* PACE HIGH: n = 20, direction held 0.7
* PACE LOW: n = 20, direction held 0.9
* DEFENSIVE SUPPRESSION: n = 9, realized label 0.3333
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
