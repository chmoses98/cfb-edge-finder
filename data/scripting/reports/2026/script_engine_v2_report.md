# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 313; settled: 201. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 24 | 13 | 11/24 | 17/24 |
| AWAY_CONTROL_STRONG | 22 | 16 | 12/22 | 17/22 |
| HOME_CONTROL_MODERATE | 34 | 27 | 15/34 | 27/34 |
| HOME_CONTROL_STRONG | 33 | 25 | 14/33 | 21/33 |

## CLOSENESS

n = 44; |margin| <= 3: 0.2727; <= 7: 0.5227; <= 8: 0.5682

## Environment

* PACE HIGH: n = 23, direction held 0.7391
* PACE LOW: n = 23, direction held 0.8696
* DEFENSIVE SUPPRESSION: n = 10, realized label 0.4
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
