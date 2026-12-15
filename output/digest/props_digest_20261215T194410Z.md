# Props Pipeline Digest -- 2026-12-15T19:44:10Z

## Run summary
- DraftKings ingestion: 277 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 353 rows (OK)
- Estimation: 630 rows written (from 630 ingested rows) -- status breakdown: {'estimated': 334, 'unsupported_market_first_scorer': 183, 'unsupported_stat_type': 81, 'no_player_match': 28, 'insufficient_history': 4}
- CLV logging: 25 newly flagged, 0 newly closed, 45 still open (2182 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|17555 | betmgm | Tyrell Shavers | recs | over | 1.0 | 0.5446 | 0.4554 | False | 2026-12-15T19:44:23Z |
| betmgm|anytd|19278 | betmgm | Max Klare | anytd | over | 0.3677 | 0.1 | 0.2677 | False | 2026-12-15T19:44:23Z |
| draftkings|397703435|0QA397703435#2405003035_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.4921 | 0.2597 | 0.2324 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399727463_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.3687 | 0.1429 | 0.2259 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399728210_13L88808Q11061966518Q20 | draftkings | Kyle Juszczyk | Anytime TD Scorer | over | 0.3173 | 0.0952 | 0.222 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003237_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.4098 | 0.1905 | 0.2193 | False | 2026-12-15T19:44:23Z |
| betmgm|anytd|17555 | betmgm | Tyrell Shavers | anytd | over | 0.2704 | 0.087 | 0.1834 | False | 2026-12-15T19:44:23Z |
| draftkings|397703577|0QA397703577#2405002523_13L88808Q1491696445Q20 | draftkings | Jaxon Smith-Njigba | 2+ TDs | over | 0.3458 | 0.1667 | 0.1792 | False | 2026-12-15T19:44:23Z |
| draftkings|397703435|0QA397703435#2405003081_13L88808Q11627968604Q20 | draftkings | Darius Cooper | Anytime TD Scorer | over | 0.2719 | 0.1111 | 0.1608 | False | 2026-12-15T19:44:23Z |
| draftkings|397642302|0QA397642302#2405614206_13L88808Q1-63262818Q20 | draftkings | Tyrell Shavers | Anytime TD Scorer | over | 0.2704 | 0.1176 | 0.1527 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404401625_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4186 | 0.2667 | 0.1519 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399727564_13L88808Q1-1146148657Q20 | draftkings | Oronde Gadsden II | Anytime TD Scorer | over | 0.2277 | 0.0833 | 0.1443 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727990_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.5953 | 0.4545 | 0.1408 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003212_13L88808Q11707072676Q20 | draftkings | Emanuel Wilson | Anytime TD Scorer | over | 0.3039 | 0.1739 | 0.13 | False | 2026-12-15T19:44:23Z |
| draftkings|397634431|0QA397634431#2404566415_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.4965 | 0.3704 | 0.1261 | False | 2026-12-14T21:17:16Z |
| draftkings|396605101|0QA396605101#2399727576_13L88808Q11108077714Q20 | draftkings | George Kittle | 2+ TDs | over | 0.2292 | 0.1053 | 0.1239 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727706_13L88808Q1-914474805Q20 | draftkings | Jaleel McLaughlin | Anytime TD Scorer | over | 0.1479 | 0.0278 | 0.1201 | False | 2026-12-14T03:55:15Z |
| draftkings|397703577|0QA397703577#2405001655_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.148 | 0.0345 | 0.1135 | False | 2026-12-15T19:44:23Z |
| draftkings|397703435|0QA397703435#2405003051_13L88808Q11750821948Q20 | draftkings | Saquon Barkley | Anytime TD Scorer | over | 0.4635 | 0.3509 | 0.1126 | False | 2026-12-14T21:17:16Z |
| draftkings|397677935|0QA397677935#2404815699_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3412 | 0.2326 | 0.1086 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399728275_13L88808Q1939681134Q20 | draftkings | Luke Farrell | Anytime TD Scorer | over | 0.1978 | 0.0909 | 0.1069 | False | 2026-12-14T03:55:15Z |
| draftkings|397642451|0QA397642451#2404609687_13L88808Q1503159412Q20 | draftkings | James Cook | 2+ TDs | over | 0.3422 | 0.2632 | 0.0791 | False | 2026-12-15T19:44:23Z |
| draftkings|397703577|0QA397703577#2405002664_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.0986 | 0.0217 | 0.0769 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399728168_13L88808Q1785301666Q20 | draftkings | Demarcus Robinson | Anytime TD Scorer | over | 0.1732 | 0.1 | 0.0732 | False | 2026-12-14T03:55:15Z |
| draftkings|397642302|0QA397642302#2404608436_13L88808Q12079458734Q20 | draftkings | Khalil Shakir | Anytime TD Scorer | over | 0.3399 | 0.2703 | 0.0696 | False | 2026-12-15T19:44:23Z |
| draftkings|397703577|0QA397703577#2405001678_13L88808Q113349962Q20 | draftkings | Saquon Barkley | 2+ TDs | over | 0.1294 | 0.0625 | 0.0669 | False | 2026-12-15T19:44:23Z |
| draftkings|396605101|0QA396605101#2399726833_13L88808Q1-345614691Q20 | draftkings | Justin Herbert | 2+ TDs | over | 0.0783 | 0.0123 | 0.066 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003177_13L88808Q1-1590192372Q20 | draftkings | Tank Bigsby | Anytime TD Scorer | over | 0.1479 | 0.0833 | 0.0645 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399728302_13L88808Q1436278619Q20 | draftkings | Brandin Cooks | Anytime TD Scorer | over | 0.1479 | 0.0833 | 0.0645 | False | 2026-12-14T03:55:15Z |
| draftkings|397642302|0QA397642302#2404609281_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.564 | 0.5 | 0.064 | False | 2026-12-15T19:44:23Z |
| draftkings|397642302|0QA397642302#2404609439_13L88808Q1-848465730Q20 | draftkings | Rome Odunze | Anytime TD Scorer | over | 0.4946 | 0.4348 | 0.0598 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399727334_13L88808Q11240135444Q20 | draftkings | Ladd McConkey | Anytime TD Scorer | over | 0.3904 | 0.3333 | 0.0571 | False | 2026-12-14T03:55:15Z |
| draftkings|397642302|0QA397642302#2404609858_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1978 | 0.1429 | 0.055 | False | 2026-12-15T19:44:23Z |
| draftkings|397642302|0QA397642302#2404609101_13L88808Q11235745545Q20 | draftkings | Keleki Latu | Anytime TD Scorer | over | 0.0819 | 0.0278 | 0.0541 | False | 2026-12-15T19:44:23Z |
| draftkings|396605101|0QA396605101#2399727812_13L88808Q1-1401059746Q20 | draftkings | Kyle Juszczyk | 2+ TDs | over | 0.0567 | 0.0083 | 0.0484 | False | 2026-12-14T03:55:15Z |
| draftkings|397642451|0QA397642451#2404610434_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.202 | 0.1538 | 0.0482 | False | 2026-12-15T19:44:23Z |
| draftkings|397642451|0QA397642451#2404610526_13L88808Q1-1587915923Q20 | draftkings | Rome Odunze | 2+ TDs | over | 0.1497 | 0.1053 | 0.0444 | False | 2026-12-15T19:44:23Z |
| draftkings|397642451|0QA397642451#2404612011_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2075 | 0.1667 | 0.0408 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404402371_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.4744 | 0.4348 | 0.0396 | False | 2026-12-14T21:17:16Z |
| draftkings|397703435|0QA397703435#2405003068_13L88808Q197731504Q20 | draftkings | Will Shipley | Anytime TD Scorer | over | 0.0911 | 0.0526 | 0.0385 | False | 2026-12-15T19:44:23Z |
| draftkings|396605101|0QA396605101#2399726661_13L88808Q1304906002Q20 | draftkings | Ladd McConkey | 2+ TDs | over | 0.0887 | 0.0556 | 0.0331 | False | 2026-12-14T03:55:15Z |
| draftkings|397703577|0QA397703577#2405002576_13L88808Q1-1357951342Q20 | draftkings | Emanuel Wilson | 2+ TDs | over | 0.0517 | 0.0196 | 0.0321 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399727932_13L88808Q11981396460Q20 | draftkings | Kaelon Black | Anytime TD Scorer | over | 0.2814 | 0.25 | 0.0314 | False | 2026-12-14T21:17:16Z |
| draftkings|397703577|0QA397703577#2405001882_13L88808Q1-477962024Q20 | draftkings | Darius Cooper | 2+ TDs | over | 0.0409 | 0.0099 | 0.031 | False | 2026-12-15T19:44:23Z |
| draftkings|397642451|0QA397642451#2405614203_13L88808Q1-1569726179Q20 | draftkings | Tyrell Shavers | 2+ TDs | over | 0.0404 | 0.0099 | 0.0305 | False | 2026-12-15T19:44:23Z |
