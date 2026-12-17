# Props Pipeline Digest -- 2026-12-17T06:13:29Z

## Run summary
- DraftKings ingestion: 704 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1080 rows (OK)
- Estimation: 1784 rows written (from 1784 ingested rows) -- status breakdown: {'estimated': 859, 'unsupported_market_first_scorer': 536, 'unsupported_stat_type': 297, 'no_player_match': 84, 'insufficient_history': 7, 'no_line_value': 1}
- CLV logging: 4 newly flagged, 0 newly closed, 113 still open (2250 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|17747 | betmgm | Jonathon Brooks | recs | over | 1.0 | 0.3587 | 0.6413 | False | 2026-12-16T21:19:34Z |
| betmgm|recs|11807 | betmgm | Jonnu Smith | recs | over | 1.0 | 0.4653 | 0.5347 | False | 2026-12-16T21:19:34Z |
| betmgm|recs|17555 | betmgm | Tyrell Shavers | recs | over | 1.0 | 0.5446 | 0.4554 | False | 2026-12-15T19:44:23Z |
| draftkings|396593736|0QA396593736#2399687382_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.5067 | 0.0952 | 0.4115 | False | 2026-12-16T09:17:55Z |
| draftkings|397677935|0QA397677935#2404815738_13L88808Q1-1141837290Q20 | draftkings | Spencer Rattler | Anytime TD Scorer | over | 0.5374 | 0.1333 | 0.404 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17782 | betmgm | Spencer Rattler | anytd | over | 0.5374 | 0.1333 | 0.404 | False | 2026-12-17T06:13:44Z |
| betmgm|anytd|19445 | betmgm | Reggie Virgil | anytd | over | 0.4676 | 0.16 | 0.3076 | False | 2026-12-16T21:19:34Z |
| draftkings|397677935|0QA397677935#2404815351_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.4925 | 0.2 | 0.2925 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|19278 | betmgm | Max Klare | anytd | over | 0.3677 | 0.1 | 0.2677 | False | 2026-12-15T19:44:23Z |
| draftkings|396593736|0QA396593736#2399687368_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3212 | 0.0769 | 0.2443 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687369_13L88808Q1401138925Q20 | draftkings | Kayshon Boutte | Anytime TD Scorer | over | 0.4084 | 0.1667 | 0.2418 | False | 2026-12-17T06:13:44Z |
| draftkings|397703435|0QA397703435#2405003035_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.4921 | 0.2597 | 0.2324 | False | 2026-12-15T19:44:23Z |
| betmgm|anytd|14464 | betmgm | Quez Watkins | anytd | over | 0.3198 | 0.0909 | 0.2289 | False | 2026-12-16T21:19:34Z |
| draftkings|396605152|0QA396605152#2399727463_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.3687 | 0.1429 | 0.2259 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399728210_13L88808Q11061966518Q20 | draftkings | Kyle Juszczyk | Anytime TD Scorer | over | 0.3173 | 0.0952 | 0.222 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003237_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.4098 | 0.1905 | 0.2193 | False | 2026-12-15T19:44:23Z |
| draftkings|397677935|0QA397677935#2404815665_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.3229 | 0.1053 | 0.2177 | False | 2026-12-16T21:19:34Z |
| draftkings|397634431|0QA397634431#2404566592_13L88808Q1-98347530Q20 | draftkings | Tyrone Tracy Jr. | Anytime TD Scorer | over | 0.401 | 0.2 | 0.201 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17555 | betmgm | Tyrell Shavers | anytd | over | 0.2704 | 0.087 | 0.1834 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404402724_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2787 | 0.0952 | 0.1834 | False | 2026-12-16T09:17:55Z |
| draftkings|397703577|0QA397703577#2405002523_13L88808Q1491696445Q20 | draftkings | Jaxon Smith-Njigba | 2+ TDs | over | 0.3458 | 0.1667 | 0.1792 | False | 2026-12-15T19:44:23Z |
| draftkings|397609935|0QA397609935#2404401217_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.5002 | 0.3226 | 0.1776 | False | 2026-12-16T09:17:55Z |
| draftkings|397677719|0QA397677719#2404815007_13L88808Q1-414028114Q20 | draftkings | Spencer Rattler | 2+ TDs | over | 0.1808 | 0.0141 | 0.1667 | False | 2026-12-16T21:19:34Z |
| draftkings|397609564|0QA397609564#2404402672_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.3733 | 0.2083 | 0.165 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404566553_13L88808Q11930260006Q20 | draftkings | Devin Singletary | Anytime TD Scorer | over | 0.2404 | 0.0769 | 0.1635 | False | 2026-12-16T09:17:55Z |
| draftkings|397703435|0QA397703435#2405003081_13L88808Q11627968604Q20 | draftkings | Darius Cooper | Anytime TD Scorer | over | 0.2719 | 0.1111 | 0.1608 | False | 2026-12-15T19:44:23Z |
| draftkings|397607357|0QA397607357#2404386427_13L88808Q1-1213243313Q20 | draftkings | Jordan Love | Anytime TD Scorer | over | 0.2814 | 0.125 | 0.1564 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2405614206_13L88808Q1-63262818Q20 | draftkings | Tyrell Shavers | Anytime TD Scorer | over | 0.2704 | 0.1176 | 0.1527 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404401625_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4186 | 0.2667 | 0.1519 | False | 2026-12-14T21:17:16Z |
| draftkings|396593735|0QA396593735#2399687349_13L88808Q1-1327690156Q20 | draftkings | Chris Rodriguez Jr. | 2+ TDs | over | 0.1581 | 0.009 | 0.1491 | False | 2026-12-16T09:17:55Z |
| draftkings|397677935|0QA397677935#2404825788_13L88808Q1-1484923211Q20 | draftkings | Jalen McMillan | Anytime TD Scorer | over | 0.3198 | 0.1739 | 0.1459 | False | 2026-12-16T21:19:34Z |
| draftkings|396593736|0QA396593736#2399687374_13L88808Q1-1683593135Q20 | draftkings | Marlin Klein | Anytime TD Scorer | over | 0.3195 | 0.1739 | 0.1456 | False | 2026-12-16T09:17:55Z |
| draftkings|396605152|0QA396605152#2399727564_13L88808Q1-1146148657Q20 | draftkings | Oronde Gadsden II | Anytime TD Scorer | over | 0.2277 | 0.0833 | 0.1443 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727990_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.5953 | 0.4545 | 0.1408 | False | 2026-12-14T03:55:15Z |
| draftkings|397677935|0QA397677935#2404815775_13L88808Q11213714519Q20 | draftkings | Noah Fant | Anytime TD Scorer | over | 0.253 | 0.1176 | 0.1353 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|17916 | betmgm | Jawhar Jordan | anytd | over | 0.3677 | 0.2353 | 0.1324 | False | 2026-12-16T21:19:34Z |
| draftkings|397703435|0QA397703435#2405003212_13L88808Q11707072676Q20 | draftkings | Emanuel Wilson | Anytime TD Scorer | over | 0.3039 | 0.1739 | 0.13 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404401525_13L88808Q1747326893Q20 | draftkings | Jonathon Brooks | Anytime TD Scorer | over | 0.2704 | 0.1429 | 0.1275 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687381_13L88808Q11696076099Q20 | draftkings | J.K. Dobbins | Anytime TD Scorer | over | 0.3275 | 0.2 | 0.1275 | False | 2026-12-16T09:17:55Z |
| draftkings|397677719|0QA397677719#2404813967_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.1483 | 0.0217 | 0.1266 | False | 2026-12-16T21:19:34Z |
| draftkings|397634431|0QA397634431#2404566415_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.4965 | 0.3704 | 0.1261 | False | 2026-12-14T21:17:16Z |
| draftkings|396605101|0QA396605101#2399727576_13L88808Q11108077714Q20 | draftkings | George Kittle | 2+ TDs | over | 0.2292 | 0.1053 | 0.1239 | False | 2026-12-14T03:55:15Z |
| draftkings|396605152|0QA396605152#2399727706_13L88808Q1-914474805Q20 | draftkings | Jaleel McLaughlin | Anytime TD Scorer | over | 0.1479 | 0.0278 | 0.1201 | False | 2026-12-14T03:55:15Z |
| draftkings|397634431|0QA397634431#2406782895_13L88808Q1-1746358002Q20 | draftkings | Jameis Winston | Anytime TD Scorer | over | 0.3634 | 0.2439 | 0.1195 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404567043_13L88808Q1392422173Q20 | draftkings | Xavier Gipson | Anytime TD Scorer | over | 0.2084 | 0.0909 | 0.1175 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687378_13L88808Q1-849064763Q20 | draftkings | Parker Washington | Anytime TD Scorer | over | 0.4084 | 0.2941 | 0.1143 | False | 2026-12-16T09:17:55Z |
| draftkings|397703577|0QA397703577#2405001655_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.148 | 0.0345 | 0.1135 | False | 2026-12-15T19:44:23Z |
| draftkings|397703435|0QA397703435#2405003051_13L88808Q11750821948Q20 | draftkings | Saquon Barkley | Anytime TD Scorer | over | 0.4635 | 0.3509 | 0.1126 | False | 2026-12-14T21:17:16Z |
| draftkings|397677935|0QA397677935#2404815699_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3412 | 0.2326 | 0.1086 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399728275_13L88808Q1939681134Q20 | draftkings | Luke Farrell | Anytime TD Scorer | over | 0.1978 | 0.0909 | 0.1069 | False | 2026-12-14T03:55:15Z |
| draftkings|397607357|0QA397607357#2404393215_13L88808Q11579636272Q20 | draftkings | Malik Willis | Anytime TD Scorer | over | 0.2935 | 0.1905 | 0.1031 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404402790_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.2015 | 0.1 | 0.1015 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687367_13L88808Q1-1444150535Q20 | draftkings | Xavier Hutchinson | Anytime TD Scorer | over | 0.3085 | 0.2083 | 0.1001 | False | 2026-12-16T09:17:55Z |
| draftkings|397634490|0QA397634490#2404567026_13L88808Q1-861767826Q20 | draftkings | Isaiah Likely | 2+ TDs | over | 0.151 | 0.0588 | 0.0922 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404567359_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.2653 | 0.1739 | 0.0914 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17747 | betmgm | Jonathon Brooks | anytd | over | 0.2704 | 0.1818 | 0.0886 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2404386746_13L88808Q1-1601930688Q20 | draftkings | Caleb Douglas | Anytime TD Scorer | over | 0.2775 | 0.1905 | 0.087 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687387_13L88808Q1-1192653454Q20 | draftkings | Trevor Lawrence | Anytime TD Scorer | over | 0.2606 | 0.1739 | 0.0867 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687377_13L88808Q11230695518Q20 | draftkings | Bhayshul Tuten | Anytime TD Scorer | over | 0.5614 | 0.4762 | 0.0852 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2399687344_13L88808Q1163343434Q20 | draftkings | Bhayshul Tuten | 2+ TDs | over | 0.1999 | 0.1176 | 0.0822 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2399687336_13L88808Q1-1010510811Q20 | draftkings | Kayshon Boutte | 2+ TDs | over | 0.0979 | 0.0164 | 0.0815 | False | 2026-12-17T06:13:44Z |
| draftkings|397642451|0QA397642451#2404609687_13L88808Q1503159412Q20 | draftkings | James Cook | 2+ TDs | over | 0.3422 | 0.2632 | 0.0791 | False | 2026-12-15T19:44:23Z |
| draftkings|397703577|0QA397703577#2405002664_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.0986 | 0.0217 | 0.0769 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399728168_13L88808Q1785301666Q20 | draftkings | Demarcus Robinson | Anytime TD Scorer | over | 0.1732 | 0.1 | 0.0732 | False | 2026-12-14T03:55:15Z |
| draftkings|397634431|0QA397634431#2404566773_13L88808Q1-534343686Q20 | draftkings | Theo Johnson | Anytime TD Scorer | over | 0.1335 | 0.0625 | 0.071 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2404608436_13L88808Q12079458734Q20 | draftkings | Khalil Shakir | Anytime TD Scorer | over | 0.3399 | 0.2703 | 0.0696 | False | 2026-12-15T19:44:23Z |
| draftkings|397634490|0QA397634490#2404567207_13L88808Q1-264458659Q20 | draftkings | Tyrone Tracy Jr. | 2+ TDs | over | 0.094 | 0.0244 | 0.0696 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2405014455_13L88808Q1-886948434Q20 | draftkings | Jawhar Jordan | Anytime TD Scorer | over | 0.3677 | 0.2985 | 0.0692 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404445330_13L88808Q1294436062Q20 | draftkings | Darren Waller | Anytime TD Scorer | over | 0.3451 | 0.2778 | 0.0674 | False | 2026-12-16T09:17:55Z |
| draftkings|397703577|0QA397703577#2405001678_13L88808Q113349962Q20 | draftkings | Saquon Barkley | 2+ TDs | over | 0.1294 | 0.0625 | 0.0669 | False | 2026-12-15T19:44:23Z |
| draftkings|396605101|0QA396605101#2399726833_13L88808Q1-345614691Q20 | draftkings | Justin Herbert | 2+ TDs | over | 0.0783 | 0.0123 | 0.066 | False | 2026-12-14T03:55:15Z |
| draftkings|397703435|0QA397703435#2405003177_13L88808Q1-1590192372Q20 | draftkings | Tank Bigsby | Anytime TD Scorer | over | 0.1479 | 0.0833 | 0.0645 | False | 2026-12-15T19:44:23Z |
| draftkings|396605152|0QA396605152#2399728302_13L88808Q1436278619Q20 | draftkings | Brandin Cooks | Anytime TD Scorer | over | 0.1479 | 0.0833 | 0.0645 | False | 2026-12-14T03:55:15Z |
| draftkings|397642302|0QA397642302#2404609281_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.564 | 0.5 | 0.064 | False | 2026-12-15T19:44:23Z |
| draftkings|396593736|0QA396593736#2399687383_13L88808Q1-271780635Q20 | draftkings | Brian Thomas Jr. | Anytime TD Scorer | over | 0.1689 | 0.1053 | 0.0636 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2404609439_13L88808Q1-848465730Q20 | draftkings | Rome Odunze | Anytime TD Scorer | over | 0.4946 | 0.4348 | 0.0598 | False | 2026-12-14T21:17:16Z |
| draftkings|396605152|0QA396605152#2399727334_13L88808Q11240135444Q20 | draftkings | Ladd McConkey | Anytime TD Scorer | over | 0.3904 | 0.3333 | 0.0571 | False | 2026-12-14T03:55:15Z |
| draftkings|397609935|0QA397609935#2404402757_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0805 | 0.0244 | 0.0561 | False | 2026-12-16T09:17:55Z |
| draftkings|397609935|0QA397609935#2404401520_13L88808Q1372601323Q20 | draftkings | Tommy Tremble | 2+ TDs | over | 0.1033 | 0.0476 | 0.0557 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2404609858_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1978 | 0.1429 | 0.055 | False | 2026-12-15T19:44:23Z |
| draftkings|396593735|0QA396593735#2399687345_13L88808Q1954782757Q20 | draftkings | Parker Washington | 2+ TDs | over | 0.0979 | 0.0435 | 0.0544 | False | 2026-12-16T09:17:55Z |
| draftkings|397634490|0QA397634490#2406783176_13L88808Q1564357304Q20 | draftkings | Jameis Winston | 2+ TDs | over | 0.0759 | 0.0217 | 0.0542 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2404609101_13L88808Q11235745545Q20 | draftkings | Keleki Latu | Anytime TD Scorer | over | 0.0819 | 0.0278 | 0.0541 | False | 2026-12-15T19:44:23Z |
| draftkings|397677719|0QA397677719#2404814799_13L88808Q1839820985Q20 | draftkings | Alvin Kamara | 2+ TDs | over | 0.0589 | 0.0083 | 0.0506 | False | 2026-12-16T21:19:34Z |
| draftkings|396593735|0QA396593735#2399687334_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0582 | 0.0076 | 0.0506 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2404386501_13L88808Q1957158759Q20 | draftkings | J. Michael Sturdivant | Anytime TD Scorer | over | 0.0967 | 0.0476 | 0.0491 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2407432686_13L88808Q1-135035926Q20 | draftkings | MarShawn Lloyd | Anytime TD Scorer | over | 0.1393 | 0.0909 | 0.0484 | False | 2026-12-16T21:19:34Z |
| draftkings|396605101|0QA396605101#2399727812_13L88808Q1-1401059746Q20 | draftkings | Kyle Juszczyk | 2+ TDs | over | 0.0567 | 0.0083 | 0.0484 | False | 2026-12-14T03:55:15Z |
| draftkings|397642451|0QA397642451#2404610434_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.202 | 0.1538 | 0.0482 | False | 2026-12-15T19:44:23Z |
| draftkings|397677935|0QA397677935#2404815406_13L88808Q1-1664922884Q20 | draftkings | Baker Mayfield | Anytime TD Scorer | over | 0.2015 | 0.1538 | 0.0476 | False | 2026-12-16T21:19:34Z |
| draftkings|397607357|0QA397607357#2404386318_13L88808Q1-1306189187Q20 | draftkings | Bo Melton | Anytime TD Scorer | over | 0.1508 | 0.1053 | 0.0455 | False | 2026-12-16T09:17:55Z |
| draftkings|397642302|0QA397642302#2404609791_13L88808Q11750193742Q20 | draftkings | Roschon Johnson | Anytime TD Scorer | over | 0.0974 | 0.0526 | 0.0448 | False | 2026-12-16T09:17:55Z |
| draftkings|397642451|0QA397642451#2404610526_13L88808Q1-1587915923Q20 | draftkings | Rome Odunze | 2+ TDs | over | 0.1497 | 0.1053 | 0.0444 | False | 2026-12-15T19:44:23Z |
| draftkings|397677719|0QA397677719#2404814958_13L88808Q1-1344177905Q20 | draftkings | Devaughn Vele | 2+ TDs | over | 0.0663 | 0.0244 | 0.0419 | False | 2026-12-16T21:19:34Z |
| draftkings|397642451|0QA397642451#2404612011_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2075 | 0.1667 | 0.0408 | False | 2026-12-15T19:44:23Z |
| draftkings|397609564|0QA397609564#2404402371_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.4744 | 0.4348 | 0.0396 | False | 2026-12-14T21:17:16Z |
| draftkings|397703435|0QA397703435#2405003068_13L88808Q197731504Q20 | draftkings | Will Shipley | Anytime TD Scorer | over | 0.0911 | 0.0526 | 0.0385 | False | 2026-12-15T19:44:23Z |
| draftkings|397677719|0QA397677719#2404825801_13L88808Q1-493311968Q20 | draftkings | Jalen McMillan | 2+ TDs | over | 0.0577 | 0.0196 | 0.0381 | False | 2026-12-16T21:19:34Z |
| draftkings|396593735|0QA396593735#2399687348_13L88808Q1-1048311142Q20 | draftkings | J.K. Dobbins | 2+ TDs | over | 0.0607 | 0.0244 | 0.0363 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2399687342_13L88808Q11568418663Q20 | draftkings | Marlin Klein | 2+ TDs | over | 0.0576 | 0.0217 | 0.0358 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687366_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.2517 | 0.2174 | 0.0343 | False | 2026-12-16T21:19:34Z |
| draftkings|397609935|0QA397609935#2404402815_13L88808Q1-2014301802Q20 | draftkings | Colbie Young | 2+ TDs | over | 0.043 | 0.009 | 0.034 | False | 2026-12-16T09:17:55Z |
| draftkings|397607183|0QA397607183#2404387130_13L88808Q1-1356601652Q20 | draftkings | Christian Watson | 2+ TDs | over | 0.2001 | 0.1667 | 0.0334 | False | 2026-12-16T09:17:55Z |
| draftkings|396605101|0QA396605101#2399726661_13L88808Q1304906002Q20 | draftkings | Ladd McConkey | 2+ TDs | over | 0.0887 | 0.0556 | 0.0331 | False | 2026-12-14T03:55:15Z |
| draftkings|397607183|0QA397607183#2404387239_13L88808Q1-95410103Q20 | draftkings | Jordan Love | 2+ TDs | over | 0.0439 | 0.011 | 0.0329 | False | 2026-12-16T09:17:55Z |
| draftkings|397677935|0QA397677935#2404815731_13L88808Q1873985604Q20 | draftkings | Juwan Johnson | Anytime TD Scorer | over | 0.1867 | 0.1538 | 0.0329 | False | 2026-12-16T21:19:34Z |
| draftkings|397703577|0QA397703577#2405002576_13L88808Q1-1357951342Q20 | draftkings | Emanuel Wilson | 2+ TDs | over | 0.0517 | 0.0196 | 0.0321 | False | 2026-12-15T19:44:23Z |
| draftkings|396593735|0QA396593735#2399687332_13L88808Q11497747421Q20 | draftkings | Xavier Hutchinson | 2+ TDs | over | 0.0534 | 0.0217 | 0.0317 | False | 2026-12-17T06:13:44Z |
| draftkings|396605152|0QA396605152#2399727932_13L88808Q11981396460Q20 | draftkings | Kaelon Black | Anytime TD Scorer | over | 0.2814 | 0.25 | 0.0314 | False | 2026-12-14T21:17:16Z |
| draftkings|397703577|0QA397703577#2405001882_13L88808Q1-477962024Q20 | draftkings | Darius Cooper | 2+ TDs | over | 0.0409 | 0.0099 | 0.031 | False | 2026-12-15T19:44:23Z |
| draftkings|397607357|0QA397607357#2404386895_13L88808Q11222312202Q20 | draftkings | Jalen Tolbert | Anytime TD Scorer | over | 0.0974 | 0.0667 | 0.0308 | False | 2026-12-16T09:17:55Z |
| draftkings|397642451|0QA397642451#2405614203_13L88808Q1-1569726179Q20 | draftkings | Tyrell Shavers | 2+ TDs | over | 0.0404 | 0.0099 | 0.0305 | False | 2026-12-15T19:44:23Z |
| draftkings|396593735|0QA396593735#2405014423_13L88808Q1-86564372Q20 | draftkings | Jawhar Jordan | 2+ TDs | over | 0.0778 | 0.0476 | 0.0302 | False | 2026-12-16T09:17:55Z |
