# Props Pipeline Digest -- 2026-12-27T20:52:38Z

## Run summary
- DraftKings ingestion: 169 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 367 rows (OK)
- Estimation: 536 rows written (from 536 ingested rows) -- status breakdown: {'estimated': 261, 'unsupported_market_first_scorer': 135, 'unsupported_stat_type': 114, 'no_player_match': 20, 'insufficient_history': 6}
- CLV logging: 1 newly flagged, 0 newly closed, 18 still open (2455 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|399482645|0QA399482645#2414072057_13L88808Q11061966518Q20 | draftkings | Kyle Juszczyk | Anytime TD Scorer | over | 0.3935 | 0.1 | 0.2935 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414071839_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.6066 | 0.4082 | 0.1984 | False | 2026-12-27T06:07:23Z |
| betmgm|anytd|19331 | betmgm | Harrison Wallace | anytd | over | 0.2404 | 0.0625 | 0.1779 | False | 2026-12-27T20:52:50Z |
| draftkings|399482915|0QA399482915#2414071743_13L88808Q11108077714Q20 | draftkings | George Kittle | 2+ TDs | over | 0.2396 | 0.0909 | 0.1487 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414072016_13L88808Q1939681134Q20 | draftkings | Luke Farrell | Anytime TD Scorer | over | 0.1978 | 0.0556 | 0.1423 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414071439_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.2697 | 0.1333 | 0.1364 | False | 2026-12-27T06:07:23Z |
| draftkings|399482915|0QA399482915#2414070902_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.3612 | 0.2439 | 0.1173 | False | 2026-12-27T06:07:23Z |
| draftkings|399343678|0QA399343678#2413228749_13L88808Q12025358379Q20 | draftkings | Tre Tucker | Anytime TD Scorer | over | 0.4021 | 0.2941 | 0.108 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414071900_13L88808Q11981396460Q20 | draftkings | Kaelon Black | Anytime TD Scorer | over | 0.3578 | 0.25 | 0.1078 | False | 2026-12-27T06:07:23Z |
| draftkings|399343678|0QA399343678#2413229214_13L88808Q1925853180Q20 | draftkings | Ian Thomas | Anytime TD Scorer | over | 0.235 | 0.1429 | 0.0921 | False | 2026-12-27T06:07:23Z |
| draftkings|399482915|0QA399482915#2414071975_13L88808Q1-1401059746Q20 | draftkings | Kyle Juszczyk | 2+ TDs | over | 0.0902 | 0.009 | 0.0812 | False | 2026-12-27T06:07:23Z |
| draftkings|399343678|0QA399343678#2413229677_13L88808Q1-741936383Q20 | draftkings | Elic Ayomanor | Anytime TD Scorer | over | 0.3799 | 0.3226 | 0.0573 | False | 2026-12-27T06:07:23Z |
| draftkings|399343858|0QA399343858#2413229646_13L88808Q1-591605316Q20 | draftkings | Tre Tucker | 2+ TDs | over | 0.0946 | 0.0435 | 0.0511 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414072185_13L88808Q1436278619Q20 | draftkings | Brandin Cooks | Anytime TD Scorer | over | 0.1479 | 0.1 | 0.0479 | False | 2026-12-27T06:07:23Z |
| draftkings|399482645|0QA399482645#2414071509_13L88808Q1-1195662886Q20 | draftkings | Cyrus Allen | Anytime TD Scorer | over | 0.1881 | 0.1429 | 0.0452 | False | 2026-12-27T06:07:23Z |
| draftkings|399343678|0QA399343678#2413229113_13L88808Q1-1734795254Q20 | draftkings | Fernando Mendoza | Anytime TD Scorer | over | 0.3173 | 0.2778 | 0.0395 | False | 2026-12-27T06:07:23Z |
| draftkings|399482915|0QA399482915#2414071843_13L88808Q1114630259Q20 | draftkings | Kaelon Black | 2+ TDs | over | 0.0734 | 0.0345 | 0.0389 | False | 2026-12-27T06:07:23Z |
| draftkings|399482915|0QA399482915#2414071673_13L88808Q1-1442390665Q20 | draftkings | Christian McCaffrey | 2+ TDs | over | 0.2577 | 0.2273 | 0.0304 | False | 2026-12-27T15:32:19Z |
