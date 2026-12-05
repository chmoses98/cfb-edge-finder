# CFB Script Engine V2 — prospective claim settlement

Methodology `cfb-script-engine/2.0.0`. FINAL_PREGAME games: 335; settled: 237. Frozen claims only; nothing re-derived. Historical counts are frequencies of past games, never chances.

## CONTROL

| Tier | n | Won | Central-50 coverage | Central-80 coverage |
|---|---|---|---|---|
| AWAY_CONTROL_MODERATE | 30 | 17 | 15/30 | 23/30 |
| AWAY_CONTROL_STRONG | 27 | 19 | 14/27 | 21/27 |
| HOME_CONTROL_MODERATE | 43 | 33 | 20/43 | 36/43 |
| HOME_CONTROL_STRONG | 38 | 30 | 18/38 | 25/38 |

## CLOSENESS

n = 53; |margin| <= 3: 0.3019; <= 7: 0.5472; <= 8: 0.5849

## Environment

* PACE HIGH: n = 29, direction held 0.7931
* PACE LOW: n = 28, direction held 0.8214
* DEFENSIVE SUPPRESSION: n = 13, realized label 0.3077
* UNAVAILABLE (explicit): {'pace': 0, 'scoring_environment': 0, 'defensive_suppression': 0}
