# Props Pipeline Digest -- 2026-12-20T20:14:25Z

## Run summary
- DraftKings ingestion: 0 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 724 rows (OK)
- Estimation: 724 rows written (from 724 ingested rows) -- status breakdown: {'estimated': 317, 'unsupported_stat_type': 290, 'unsupported_market_first_scorer': 105, 'no_player_match': 7, 'insufficient_history': 4, 'no_line_value': 1}
- CLV logging: 1 newly flagged, 0 newly closed, 10 still open (2282 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|anytd|17782 | betmgm | Spencer Rattler | anytd | over | 0.5374 | 0.1333 | 0.404 | False | 2026-12-17T06:13:44Z |
| betmgm|anytd|19445 | betmgm | Reggie Virgil | anytd | over | 0.4676 | 0.16 | 0.3076 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|19278 | betmgm | Max Klare | anytd | over | 0.3677 | 0.1 | 0.2677 | False | 2026-12-15T19:44:23Z |
| betmgm|anytd|14464 | betmgm | Quez Watkins | anytd | over | 0.3198 | 0.0909 | 0.2289 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|17763 | betmgm | Jalen McMillan | anytd | over | 0.3198 | 0.1818 | 0.138 | False | 2026-12-17T20:43:00Z |
| betmgm|anytd|17916 | betmgm | Jawhar Jordan | anytd | over | 0.3677 | 0.2353 | 0.1324 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|17747 | betmgm | Jonathon Brooks | anytd | over | 0.2704 | 0.1818 | 0.0886 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17971 | betmgm | Anthony Gould | anytd | over | 0.2015 | 0.1379 | 0.0636 | False | 2026-12-20T20:14:40Z |
| betmgm|anytd|19327 | betmgm | J. Michael Sturdivant | anytd | over | 0.0967 | 0.0513 | 0.0454 | False | 2026-12-19T05:33:02Z |
| betmgm|anytd|19233 | betmgm | Jordyn Tyson | anytd | over | 0.2277 | 0.1905 | 0.0372 | False | 2026-12-19T05:33:02Z |
