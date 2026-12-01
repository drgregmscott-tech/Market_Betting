# Props Pipeline Digest -- 2026-12-01T02:43:50Z

## Run summary
- DraftKings ingestion: 183 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 20 rows (OK)
- Estimation: 203 rows written (from 203 ingested rows) -- status breakdown: {'estimated': 125, 'unsupported_market_first_scorer': 44, 'no_player_match': 21, 'unsupported_stat_type': 9, 'insufficient_history': 4}
- CLV logging: 16 newly flagged, 0 newly closed, 23 still open (1897 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|393900236|0QA393900236#2387462913_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.5822 | 0.3175 | 0.2647 | False | 2026-12-01T02:44:04Z |
| draftkings|393936333|0QA393936333#2387671989_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.4125 | 0.1538 | 0.2586 | False | 2026-11-30T08:47:21Z |
| draftkings|393995436|0QA393995436#2388023961_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.6197 | 0.4082 | 0.2115 | False | 2026-12-01T02:44:04Z |
| draftkings|394208965|0QA394208965#2388990961_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.252 | 0.0909 | 0.1611 | False | 2026-12-01T02:44:04Z |
| draftkings|393936333|0QA393936333#2387671988_13L88808Q11061329834Q20 | draftkings | Emmett Johnson | 2+ TDs | over | 0.2176 | 0.0625 | 0.1551 | False | 2026-12-01T02:44:04Z |
| draftkings|394016501|0QA394016501#2388111720_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5873 | 0.4444 | 0.1428 | False | 2026-12-01T02:44:04Z |
| draftkings|393995436|0QA393995436#2388023967_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.6106 | 0.4762 | 0.1344 | False | 2026-12-01T02:44:04Z |
| draftkings|393915666|0QA393915666#2387558324_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.5455 | 0.4255 | 0.12 | False | 2026-12-01T02:44:04Z |
| draftkings|394208965|0QA394208965#2388990998_13L88808Q1-1327690156Q20 | draftkings | Chris Rodriguez Jr. | 2+ TDs | over | 0.2434 | 0.125 | 0.1184 | False | 2026-12-01T02:44:04Z |
| draftkings|394208965|0QA394208965#2388990960_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2883 | 0.1739 | 0.1144 | False | 2026-12-01T02:44:04Z |
| draftkings|393995436|0QA393995436#2388023960_13L88808Q1-848465730Q20 | draftkings | Rome Odunze | Anytime TD Scorer | over | 0.4437 | 0.339 | 0.1047 | False | 2026-12-01T02:44:04Z |
| draftkings|393900236|0QA393900236#2387462924_13L88808Q1-985183007Q20 | draftkings | Andrew Armstrong | Anytime TD Scorer | over | 0.1575 | 0.0588 | 0.0987 | False | 2026-12-01T02:44:04Z |
| draftkings|393900236|0QA393900236#2387462916_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.4157 | 0.3175 | 0.0982 | False | 2026-11-30T08:47:21Z |
| draftkings|393915666|0QA393915666#2387558310_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.3801 | 0.2857 | 0.0944 | False | 2026-12-01T02:44:04Z |
| draftkings|393900236|0QA393900236#2387462907_13L88808Q1-1604380439Q20 | draftkings | Xavier Smith | Anytime TD Scorer | over | 0.2015 | 0.1176 | 0.0838 | False | 2026-11-30T08:47:21Z |
| draftkings|393995436|0QA393995436#2388023974_13L88808Q1-1192653454Q20 | draftkings | Trevor Lawrence | Anytime TD Scorer | over | 0.1978 | 0.1429 | 0.055 | False | 2026-12-01T02:44:04Z |
| draftkings|394208965|0QA394208965#2388990963_13L88808Q1-1587915923Q20 | draftkings | Rome Odunze | 2+ TDs | over | 0.1174 | 0.0625 | 0.0549 | False | 2026-12-01T02:44:04Z |
| draftkings|393936333|0QA393936333#2387671990_13L88808Q1321951862Q20 | draftkings | Travis Kelce | 2+ TDs | over | 0.1017 | 0.0526 | 0.0491 | False | 2026-11-30T08:47:21Z |
| draftkings|393900236|0QA393900236#2387462922_13L88808Q1-1195662886Q20 | draftkings | Cyrus Allen | Anytime TD Scorer | over | 0.1441 | 0.0952 | 0.0488 | False | 2026-11-30T08:47:21Z |
| draftkings|393900236|0QA393900236#2387462901_13L88808Q12008738677Q20 | draftkings | Kyren Williams | Anytime TD Scorer | over | 0.472 | 0.4255 | 0.0465 | False | 2026-12-01T02:44:04Z |
| draftkings|393936333|0QA393936333#2387671975_13L88808Q11181433178Q20 | draftkings | Blake Corum | 2+ TDs | over | 0.1978 | 0.1538 | 0.0439 | False | 2026-11-30T08:47:21Z |
| draftkings|393995436|0QA393995436#2388023972_13L88808Q1-271780635Q20 | draftkings | Brian Thomas Jr. | Anytime TD Scorer | over | 0.2847 | 0.2439 | 0.0408 | False | 2026-12-01T02:44:04Z |
| draftkings|393936333|0QA393936333#2387671976_13L88808Q1-166127884Q20 | draftkings | Kyren Williams | 2+ TDs | over | 0.1348 | 0.1 | 0.0348 | False | 2026-11-30T08:47:21Z |
