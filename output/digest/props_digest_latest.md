# Props Pipeline Digest -- 2026-12-14T21:17:03Z

## Run summary
- DraftKings ingestion: 218 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 97 rows (OK)
- Estimation: 315 rows written (from 315 ingested rows) -- status breakdown: {'estimated': 180, 'unsupported_market_first_scorer': 81, 'unsupported_stat_type': 34, 'no_player_match': 20}
- CLV logging: 8 newly flagged, 0 newly closed, 35 still open (2157 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|396351587|0QA396351587#2398655333_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.5067 | 0.1667 | 0.34 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655354_13L88808Q11402568200Q20 | draftkings | Pat Freiermuth | Anytime TD Scorer | over | 0.4326 | 0.1538 | 0.2787 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727463_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.3687 | 0.1429 | 0.2259 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399728210_13L88808Q11061966518Q20 | draftkings | Kyle Juszczyk | Anytime TD Scorer | over | 0.3173 | 0.0952 | 0.222 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655355_13L88808Q11098635253Q20 | draftkings | Max Hurleman | Anytime TD Scorer | over | 0.253 | 0.0769 | 0.1761 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655342_13L88808Q1-1192653454Q20 | draftkings | Trevor Lawrence | Anytime TD Scorer | over | 0.3184 | 0.1538 | 0.1646 | False | 2026-12-14T03:55:15Z |
| draftkings|397609564|0QA397609564#2404401625_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4186 | 0.2667 | 0.1519 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399727564_13L88808Q1-1146148657Q20 | draftkings | Oronde Gadsden II | Anytime TD Scorer | over | 0.2277 | 0.0833 | 0.1443 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727990_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.5953 | 0.4545 | 0.1408 | False | 2026-12-14T03:55:15Z |
| draftkings|396363266|0QA396363266#2398691588_13L88808Q1-1327690156Q20 | draftkings | Chris Rodriguez Jr. | 2+ TDs | over | 0.1581 | 0.0196 | 0.1385 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2402774830_13L88808Q11696076099Q20 | draftkings | J.K. Dobbins | Anytime TD Scorer | over | 0.2212 | 0.0909 | 0.1303 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655335_13L88808Q11230695518Q20 | draftkings | Bhayshul Tuten | Anytime TD Scorer | over | 0.5618 | 0.4348 | 0.127 | False | 2026-12-14T03:55:15Z |
| draftkings|397634431|0QA397634431#2404566415_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.4965 | 0.3704 | 0.1261 | False | 2026-12-14T21:17:16Z |
| draftkings|396605101|0QA396605101#2399727576_13L88808Q11108077714Q20 | draftkings | George Kittle | 2+ TDs | over | 0.2292 | 0.1053 | 0.1239 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727706_13L88808Q1-914474805Q20 | draftkings | Jaleel McLaughlin | Anytime TD Scorer | over | 0.1479 | 0.0278 | 0.1201 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003051_13L88808Q11750821948Q20 | draftkings | Saquon Barkley | Anytime TD Scorer | over | 0.4635 | 0.3509 | 0.1126 | False | 2026-12-14T21:17:16Z |
| draftkings|397677935|0QA397677935#2404815699_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3412 | 0.2326 | 0.1086 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399728275_13L88808Q1939681134Q20 | draftkings | Luke Farrell | Anytime TD Scorer | over | 0.1978 | 0.0909 | 0.1069 | False | 2026-12-14T03:55:15Z |
| draftkings|396363266|0QA396363266#2398691587_13L88808Q1163343434Q20 | draftkings | Bhayshul Tuten | 2+ TDs | over | 0.2002 | 0.0952 | 0.105 | False | 2026-12-14T03:55:15Z |
| draftkings|396363266|0QA396363266#2398691522_13L88808Q1-162258478Q20 | draftkings | Pat Freiermuth | 2+ TDs | over | 0.1111 | 0.0164 | 0.0947 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655352_13L88808Q11665380004Q20 | draftkings | Roman Wilson | Anytime TD Scorer | over | 0.1521 | 0.0625 | 0.0896 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655337_13L88808Q1-271780635Q20 | draftkings | Brian Thomas Jr. | Anytime TD Scorer | over | 0.2415 | 0.1538 | 0.0876 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399728168_13L88808Q1785301666Q20 | draftkings | Demarcus Robinson | Anytime TD Scorer | over | 0.1732 | 0.1 | 0.0732 | False | 2026-12-14T03:55:15Z |
| draftkings|396605101|0QA396605101#2399726833_13L88808Q1-345614691Q20 | draftkings | Justin Herbert | 2+ TDs | over | 0.0783 | 0.0123 | 0.066 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399728302_13L88808Q1436278619Q20 | draftkings | Brandin Cooks | Anytime TD Scorer | over | 0.1479 | 0.0833 | 0.0645 | False | 2026-12-14T03:55:15Z |
| draftkings|397642302|0QA397642302#2404609439_13L88808Q1-848465730Q20 | draftkings | Rome Odunze | Anytime TD Scorer | over | 0.4946 | 0.4348 | 0.0598 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399727334_13L88808Q11240135444Q20 | draftkings | Ladd McConkey | Anytime TD Scorer | over | 0.3904 | 0.3333 | 0.0571 | False | 2026-12-14T03:55:15Z |
| draftkings|396605101|0QA396605101#2399727812_13L88808Q1-1401059746Q20 | draftkings | Kyle Juszczyk | 2+ TDs | over | 0.0567 | 0.0083 | 0.0484 | False | 2026-12-14T03:55:15Z |
| draftkings|396363266|0QA396363266#2398691597_13L88808Q1274701345Q20 | draftkings | Trevor Lawrence | 2+ TDs | over | 0.0571 | 0.0152 | 0.042 | False | 2026-12-14T03:55:15Z |
| draftkings|397609564|0QA397609564#2404402371_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.4744 | 0.4348 | 0.0396 | False | 2026-12-14T21:17:16Z |
| draftkings|396351587|0QA396351587#2398655348_13L88808Q11791428316Q20 | draftkings | DK Metcalf | Anytime TD Scorer | over | 0.2666 | 0.2273 | 0.0393 | False | 2026-12-14T03:55:15Z |
| draftkings|396351587|0QA396351587#2398655353_13L88808Q1-1532462247Q20 | draftkings | Darnell Washington | Anytime TD Scorer | over | 0.1617 | 0.125 | 0.0367 | False | 2026-12-14T03:55:15Z |
| draftkings|396605101|0QA396605101#2399726661_13L88808Q1304906002Q20 | draftkings | Ladd McConkey | 2+ TDs | over | 0.0887 | 0.0556 | 0.0331 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727932_13L88808Q11981396460Q20 | draftkings | Kaelon Black | Anytime TD Scorer | over | 0.2814 | 0.25 | 0.0314 | False | 2026-12-14T21:17:16Z |
| draftkings|396351587|0QA396351587#2398655340_13L88808Q1-292926888Q20 | draftkings | Nate Boerkircher | Anytime TD Scorer | over | 0.1306 | 0.1 | 0.0306 | False | 2026-12-14T21:17:16Z |
