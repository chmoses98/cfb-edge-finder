# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 310; settled: 190. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 22 | 12 | 10/22 | 16/22 |
| AWAY_CONTROL_STRONG | 21 | 15 | 11/21 | 16/21 |
| HOME_CONTROL_MODERATE | 33 | 26 | 14/33 | 26/33 |
| HOME_CONTROL_STRONG | 32 | 24 | 14/32 | 21/32 |

## CLOSENESS

n = 41; |margin| <= 3: 0.2683; <= 7: 0.5366; <= 8: 0.5854

## Environment

* PACE HIGH: n = 21, direction held 0.7143
* PACE LOW: n = 20, direction held 0.9
* DEFENSIVE SUPPRESSION: n = 10, realized label 0.4
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
