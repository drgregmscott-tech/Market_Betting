# Props Pipeline Digest -- 2026-12-20T05:23:52Z

## Run summary
- DraftKings ingestion: 713 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1095 rows (OK)
- Estimation: 1808 rows written (from 1808 ingested rows) -- status breakdown: {'estimated': 836, 'unsupported_market_first_scorer': 471, 'unsupported_stat_type': 382, 'no_player_match': 107, 'insufficient_history': 11, 'no_line_value': 1}
- CLV logging: 16 newly flagged, 0 newly closed, 98 still open (2281 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|17747 | betmgm | Jonathon Brooks | recs | over | 1.0 | 0.3587 | 0.6413 | False | 2026-12-16T21:19:34Z |
| betmgm|recs|11807 | betmgm | Jonnu Smith | recs | over | 1.0 | 0.4653 | 0.5347 | False | 2026-12-16T21:19:34Z |
| betmgm|recs|17763 | betmgm | Jalen McMillan | recs | over | 0.9989 | 0.5101 | 0.4888 | False | 2026-12-18T05:43:55Z |
| betmgm|recs|17045 | betmgm | Xavier Gipson | recs | over | 1.0 | 0.5835 | 0.4165 | False | 2026-12-19T19:58:00Z |
| draftkings|396593736|0QA396593736#2399687382_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.5067 | 0.0952 | 0.4115 | False | 2026-12-16T09:17:55Z |
| betmgm|recs|17919 | betmgm | Josh Williams | recs | over | 0.9989 | 0.5941 | 0.4048 | False | 2026-12-19T05:33:02Z |
| draftkings|397677935|0QA397677935#2404815738_13L88808Q1-1141837290Q20 | draftkings | Spencer Rattler | Anytime TD Scorer | over | 0.5374 | 0.1333 | 0.404 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17782 | betmgm | Spencer Rattler | anytd | over | 0.5374 | 0.1333 | 0.404 | False | 2026-12-17T06:13:44Z |
| draftkings|397709589|0QA397709589#2407639481_13L88808Q12077388378Q20 | draftkings | Brian Robinson Jr. | Anytime TD Scorer | over | 0.5001 | 0.1538 | 0.3462 | False | 2026-12-19T23:16:18Z |
| draftkings|397707199|0QA397707199#2405018751_13L88808Q11714132096Q20 | draftkings | Josh Cuevas | Anytime TD Scorer | over | 0.3935 | 0.0769 | 0.3165 | False | 2026-12-20T05:24:09Z |
| betmgm|anytd|19445 | betmgm | Reggie Virgil | anytd | over | 0.4676 | 0.16 | 0.3076 | False | 2026-12-16T21:19:34Z |
| draftkings|397677935|0QA397677935#2404815351_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.4925 | 0.2 | 0.2925 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|19278 | betmgm | Max Klare | anytd | over | 0.3677 | 0.1 | 0.2677 | False | 2026-12-15T19:44:23Z |
| draftkings|396593736|0QA396593736#2399687368_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3212 | 0.0769 | 0.2443 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687369_13L88808Q1401138925Q20 | draftkings | Kayshon Boutte | Anytime TD Scorer | over | 0.4084 | 0.1667 | 0.2418 | False | 2026-12-17T06:13:44Z |
| betmgm|anytd|14464 | betmgm | Quez Watkins | anytd | over | 0.3198 | 0.0909 | 0.2289 | False | 2026-12-16T21:19:34Z |
| draftkings|397677935|0QA397677935#2404815665_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.3229 | 0.1053 | 0.2177 | False | 2026-12-16T21:19:34Z |
| draftkings|397621389|0QA397621389#2404478262_13L88808Q1-1278315442Q20 | draftkings | Quez Watkins | Anytime TD Scorer | over | 0.3198 | 0.1053 | 0.2146 | False | 2026-12-20T05:24:09Z |
| draftkings|397634431|0QA397634431#2404566592_13L88808Q1-98347530Q20 | draftkings | Tyrone Tracy Jr. | Anytime TD Scorer | over | 0.401 | 0.2 | 0.201 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404402724_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2787 | 0.0952 | 0.1834 | False | 2026-12-16T09:17:55Z |
| draftkings|397609935|0QA397609935#2404401217_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.5002 | 0.3226 | 0.1776 | False | 2026-12-16T09:17:55Z |
| draftkings|397709589|0QA397709589#2405029041_13L88808Q1711352811Q20 | draftkings | John Bates | Anytime TD Scorer | over | 0.2059 | 0.0385 | 0.1674 | False | 2026-12-18T05:43:55Z |
| draftkings|397677719|0QA397677719#2404815007_13L88808Q1-414028114Q20 | draftkings | Spencer Rattler | 2+ TDs | over | 0.1808 | 0.0141 | 0.1667 | False | 2026-12-16T21:19:34Z |
| draftkings|397609564|0QA397609564#2404402672_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.3733 | 0.2083 | 0.165 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404566553_13L88808Q11930260006Q20 | draftkings | Devin Singletary | Anytime TD Scorer | over | 0.2404 | 0.0769 | 0.1635 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2404386427_13L88808Q1-1213243313Q20 | draftkings | Jordan Love | Anytime TD Scorer | over | 0.2814 | 0.125 | 0.1564 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404401625_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4186 | 0.2667 | 0.1519 | False | 2026-12-14T21:17:16Z |
| draftkings|397677935|0QA397677935#2404825788_13L88808Q1-1484923211Q20 | draftkings | Jalen McMillan | Anytime TD Scorer | over | 0.3198 | 0.1739 | 0.1459 | False | 2026-12-16T21:19:34Z |
| draftkings|397709852|0QA397709852#2407726433_13L88808Q1-2016866086Q20 | draftkings | Brian Robinson Jr. | 2+ TDs | over | 0.1535 | 0.0132 | 0.1403 | False | 2026-12-19T23:16:18Z |
| betmgm|anytd|17763 | betmgm | Jalen McMillan | anytd | over | 0.3198 | 0.1818 | 0.138 | False | 2026-12-17T20:43:00Z |
| draftkings|397677935|0QA397677935#2404815775_13L88808Q11213714519Q20 | draftkings | Noah Fant | Anytime TD Scorer | over | 0.253 | 0.1176 | 0.1353 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|17916 | betmgm | Jawhar Jordan | anytd | over | 0.3677 | 0.2353 | 0.1324 | False | 2026-12-16T21:19:34Z |
| draftkings|396593736|0QA396593736#2399687381_13L88808Q11696076099Q20 | draftkings | J.K. Dobbins | Anytime TD Scorer | over | 0.3275 | 0.2 | 0.1275 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404401525_13L88808Q1747326893Q20 | draftkings | Jonathon Brooks | Anytime TD Scorer | over | 0.2704 | 0.1429 | 0.1275 | False | 2026-12-16T09:17:55Z |
| draftkings|397677719|0QA397677719#2404813967_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.1483 | 0.0217 | 0.1266 | False | 2026-12-16T21:19:34Z |
| draftkings|397634431|0QA397634431#2404566415_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.4965 | 0.3704 | 0.1261 | False | 2026-12-14T21:17:16Z |
| draftkings|397709589|0QA397709589#2405029066_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.2015 | 0.0769 | 0.1246 | False | 2026-12-18T05:43:55Z |
| draftkings|397634431|0QA397634431#2406782895_13L88808Q1-1746358002Q20 | draftkings | Jameis Winston | Anytime TD Scorer | over | 0.3634 | 0.2439 | 0.1195 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404567043_13L88808Q1392422173Q20 | draftkings | Xavier Gipson | Anytime TD Scorer | over | 0.2084 | 0.0909 | 0.1175 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687378_13L88808Q1-849064763Q20 | draftkings | Parker Washington | Anytime TD Scorer | over | 0.4084 | 0.2941 | 0.1143 | False | 2026-12-16T09:17:55Z |
| draftkings|397677935|0QA397677935#2404815699_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3412 | 0.2326 | 0.1086 | False | 2026-12-14T21:17:16Z |
| draftkings|397709589|0QA397709589#2405029114_13L88808Q11180641602Q20 | draftkings | Nick Muse | Anytime TD Scorer | over | 0.1575 | 0.0526 | 0.1049 | False | 2026-12-18T05:43:55Z |
| draftkings|397621389|0QA397621389#2404476434_13L88808Q1-348566577Q20 | draftkings | Seth McGowan | Anytime TD Scorer | over | 0.2709 | 0.1667 | 0.1042 | False | 2026-12-20T05:24:09Z |
| draftkings|397707199|0QA397707199#2405018720_13L88808Q11994625172Q20 | draftkings | Justice Hill | Anytime TD Scorer | over | 0.3164 | 0.2128 | 0.1036 | False | 2026-12-20T05:24:09Z |
| draftkings|397607357|0QA397607357#2404393215_13L88808Q11579636272Q20 | draftkings | Malik Willis | Anytime TD Scorer | over | 0.2935 | 0.1905 | 0.1031 | False | 2026-12-16T09:17:55Z |
| draftkings|397609564|0QA397609564#2404402790_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.2015 | 0.1 | 0.1015 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687367_13L88808Q1-1444150535Q20 | draftkings | Xavier Hutchinson | Anytime TD Scorer | over | 0.3085 | 0.2083 | 0.1001 | False | 2026-12-16T09:17:55Z |
| draftkings|397707199|0QA397707199#2405018273_13L88808Q11402568200Q20 | draftkings | Pat Freiermuth | Anytime TD Scorer | over | 0.3522 | 0.2597 | 0.0925 | False | 2026-12-20T05:24:09Z |
| draftkings|397634490|0QA397634490#2404567026_13L88808Q1-861767826Q20 | draftkings | Isaiah Likely | 2+ TDs | over | 0.151 | 0.0588 | 0.0922 | False | 2026-12-16T09:17:55Z |
| draftkings|397634431|0QA397634431#2404567359_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.2653 | 0.1739 | 0.0914 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|17747 | betmgm | Jonathon Brooks | anytd | over | 0.2704 | 0.1818 | 0.0886 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2404386746_13L88808Q1-1601930688Q20 | draftkings | Caleb Douglas | Anytime TD Scorer | over | 0.2775 | 0.1905 | 0.087 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2404386629_13L88808Q1-1729052018Q20 | draftkings | Jaylen Wright | Anytime TD Scorer | over | 0.1978 | 0.1111 | 0.0867 | False | 2026-12-18T15:12:52Z |
| draftkings|396593736|0QA396593736#2399687377_13L88808Q11230695518Q20 | draftkings | Bhayshul Tuten | Anytime TD Scorer | over | 0.5614 | 0.4762 | 0.0852 | False | 2026-12-16T09:17:55Z |
| draftkings|397707336|0QA397707336#2405018392_13L88808Q1-966863650Q20 | draftkings | Josh Cuevas | 2+ TDs | over | 0.0902 | 0.0066 | 0.0836 | False | 2026-12-20T05:24:09Z |
| draftkings|396593735|0QA396593735#2399687344_13L88808Q1163343434Q20 | draftkings | Bhayshul Tuten | 2+ TDs | over | 0.1999 | 0.1176 | 0.0822 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2399687336_13L88808Q1-1010510811Q20 | draftkings | Kayshon Boutte | 2+ TDs | over | 0.0979 | 0.0164 | 0.0815 | False | 2026-12-17T06:13:44Z |
| draftkings|397707199|0QA397707199#2405018369_13L88808Q11098635253Q20 | draftkings | Max Hurleman | Anytime TD Scorer | over | 0.1732 | 0.0952 | 0.078 | False | 2026-12-20T05:24:09Z |
| draftkings|397634431|0QA397634431#2404566773_13L88808Q1-534343686Q20 | draftkings | Theo Johnson | Anytime TD Scorer | over | 0.1335 | 0.0625 | 0.071 | False | 2026-12-16T09:17:55Z |
| draftkings|397634490|0QA397634490#2404567207_13L88808Q1-264458659Q20 | draftkings | Tyrone Tracy Jr. | 2+ TDs | over | 0.094 | 0.0244 | 0.0696 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2405014455_13L88808Q1-886948434Q20 | draftkings | Jawhar Jordan | Anytime TD Scorer | over | 0.3677 | 0.2985 | 0.0692 | False | 2026-12-16T09:17:55Z |
| draftkings|396593736|0QA396593736#2399687383_13L88808Q1-271780635Q20 | draftkings | Brian Thomas Jr. | Anytime TD Scorer | over | 0.1689 | 0.1053 | 0.0636 | False | 2026-12-16T09:17:55Z |
| draftkings|397609935|0QA397609935#2404402757_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0805 | 0.0244 | 0.0561 | False | 2026-12-16T09:17:55Z |
| draftkings|397609935|0QA397609935#2404401520_13L88808Q1372601323Q20 | draftkings | Tommy Tremble | 2+ TDs | over | 0.1033 | 0.0476 | 0.0557 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2399687345_13L88808Q1954782757Q20 | draftkings | Parker Washington | 2+ TDs | over | 0.0979 | 0.0435 | 0.0544 | False | 2026-12-16T09:17:55Z |
| draftkings|397634490|0QA397634490#2406783176_13L88808Q1564357304Q20 | draftkings | Jameis Winston | 2+ TDs | over | 0.0759 | 0.0217 | 0.0542 | False | 2026-12-16T09:17:55Z |
| draftkings|397677719|0QA397677719#2404814799_13L88808Q1839820985Q20 | draftkings | Alvin Kamara | 2+ TDs | over | 0.0589 | 0.0083 | 0.0506 | False | 2026-12-16T21:19:34Z |
| draftkings|396593735|0QA396593735#2399687334_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0582 | 0.0076 | 0.0506 | False | 2026-12-16T09:17:55Z |
| draftkings|397621389|0QA397621389#2404472986_13L88808Q1-741936383Q20 | draftkings | Elic Ayomanor | Anytime TD Scorer | over | 0.2885 | 0.2381 | 0.0504 | False | 2026-12-20T05:24:09Z |
| draftkings|397607357|0QA397607357#2404386501_13L88808Q1957158759Q20 | draftkings | J. Michael Sturdivant | Anytime TD Scorer | over | 0.0967 | 0.0476 | 0.0491 | False | 2026-12-16T09:17:55Z |
| draftkings|397607357|0QA397607357#2407432686_13L88808Q1-135035926Q20 | draftkings | MarShawn Lloyd | Anytime TD Scorer | over | 0.1393 | 0.0909 | 0.0484 | False | 2026-12-16T21:19:34Z |
| draftkings|397621370|0QA397621370#2404478235_13L88808Q11759502867Q20 | draftkings | Quez Watkins | 2+ TDs | over | 0.0577 | 0.0099 | 0.0478 | False | 2026-12-20T05:24:09Z |
| draftkings|397677935|0QA397677935#2404815406_13L88808Q1-1664922884Q20 | draftkings | Baker Mayfield | Anytime TD Scorer | over | 0.2015 | 0.1538 | 0.0476 | False | 2026-12-16T21:19:34Z |
| draftkings|397607357|0QA397607357#2404386318_13L88808Q1-1306189187Q20 | draftkings | Bo Melton | Anytime TD Scorer | over | 0.1508 | 0.1053 | 0.0455 | False | 2026-12-16T09:17:55Z |
| betmgm|anytd|19327 | betmgm | J. Michael Sturdivant | anytd | over | 0.0967 | 0.0513 | 0.0454 | False | 2026-12-19T05:33:02Z |
| draftkings|397707199|0QA397707199#2405023190_13L88808Q1-511742258Q20 | draftkings | Rashod Bateman | Anytime TD Scorer | over | 0.1881 | 0.1429 | 0.0452 | False | 2026-12-20T05:24:09Z |
| draftkings|397634431|0QA397634431#2404567198_13L88808Q1466829631Q20 | draftkings | Harold Fannin Jr. | Anytime TD Scorer | over | 0.3346 | 0.2899 | 0.0447 | False | 2026-12-19T05:33:02Z |
| draftkings|397621389|0QA397621389#2404473266_13L88808Q1546774868Q20 | draftkings | Calvin Ridley | Anytime TD Scorer | over | 0.1441 | 0.1 | 0.0441 | False | 2026-12-20T05:24:09Z |
| draftkings|397677719|0QA397677719#2404814958_13L88808Q1-1344177905Q20 | draftkings | Devaughn Vele | 2+ TDs | over | 0.0663 | 0.0244 | 0.0419 | False | 2026-12-16T21:19:34Z |
| draftkings|397609564|0QA397609564#2404402371_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.4744 | 0.4348 | 0.0396 | False | 2026-12-14T21:17:16Z |
| draftkings|397677719|0QA397677719#2404825801_13L88808Q1-493311968Q20 | draftkings | Jalen McMillan | 2+ TDs | over | 0.0577 | 0.0196 | 0.0381 | False | 2026-12-16T21:19:34Z |
| betmgm|anytd|19233 | betmgm | Jordyn Tyson | anytd | over | 0.2277 | 0.1905 | 0.0372 | False | 2026-12-19T05:33:02Z |
| draftkings|397677935|0QA397677935#2404815637_13L88808Q1343842808Q20 | draftkings | Jordyn Tyson | Anytime TD Scorer | over | 0.2277 | 0.1905 | 0.0372 | False | 2026-12-19T23:16:18Z |
| draftkings|397707336|0QA397707336#2405017622_13L88808Q1-162258478Q20 | draftkings | Pat Freiermuth | 2+ TDs | over | 0.071 | 0.0345 | 0.0365 | False | 2026-12-20T05:24:09Z |
| draftkings|396593735|0QA396593735#2399687348_13L88808Q1-1048311142Q20 | draftkings | J.K. Dobbins | 2+ TDs | over | 0.0607 | 0.0244 | 0.0363 | False | 2026-12-16T09:17:55Z |
| draftkings|397707336|0QA397707336#2405018151_13L88808Q11746484724Q20 | draftkings | Derrick Henry | 2+ TDs | over | 0.2257 | 0.1905 | 0.0352 | False | 2026-12-20T05:24:09Z |
| draftkings|397707199|0QA397707199#2405018662_13L88808Q12018204784Q20 | draftkings | Zay Flowers | Anytime TD Scorer | over | 0.3985 | 0.3636 | 0.0349 | False | 2026-12-20T05:24:09Z |
| draftkings|396593736|0QA396593736#2399687379_13L88808Q1-992648746Q20 | draftkings | Jakobi Meyers | Anytime TD Scorer | over | 0.252 | 0.2174 | 0.0346 | False | 2026-12-18T05:43:55Z |
| draftkings|396593736|0QA396593736#2399687366_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.2517 | 0.2174 | 0.0343 | False | 2026-12-16T21:19:34Z |
| draftkings|397609935|0QA397609935#2404402815_13L88808Q1-2014301802Q20 | draftkings | Colbie Young | 2+ TDs | over | 0.043 | 0.009 | 0.034 | False | 2026-12-16T09:17:55Z |
| draftkings|397707336|0QA397707336#2405018202_13L88808Q1-1364480320Q20 | draftkings | Zay Flowers | 2+ TDs | over | 0.0927 | 0.0588 | 0.0339 | False | 2026-12-20T05:24:09Z |
| draftkings|397607183|0QA397607183#2404387130_13L88808Q1-1356601652Q20 | draftkings | Christian Watson | 2+ TDs | over | 0.2001 | 0.1667 | 0.0334 | False | 2026-12-16T09:17:55Z |
| draftkings|397607183|0QA397607183#2404387239_13L88808Q1-95410103Q20 | draftkings | Jordan Love | 2+ TDs | over | 0.0439 | 0.011 | 0.0329 | False | 2026-12-16T09:17:55Z |
| draftkings|397677935|0QA397677935#2404815731_13L88808Q1873985604Q20 | draftkings | Juwan Johnson | Anytime TD Scorer | over | 0.1867 | 0.1538 | 0.0329 | False | 2026-12-16T21:19:34Z |
| draftkings|397707336|0QA397707336#2405018341_13L88808Q11902362131Q20 | draftkings | Justice Hill | 2+ TDs | over | 0.0564 | 0.0244 | 0.032 | False | 2026-12-20T05:24:09Z |
| draftkings|396593735|0QA396593735#2399687332_13L88808Q11497747421Q20 | draftkings | Xavier Hutchinson | 2+ TDs | over | 0.0534 | 0.0217 | 0.0317 | False | 2026-12-17T06:13:44Z |
| draftkings|397607357|0QA397607357#2404386895_13L88808Q11222312202Q20 | draftkings | Jalen Tolbert | Anytime TD Scorer | over | 0.0974 | 0.0667 | 0.0308 | False | 2026-12-16T09:17:55Z |
| draftkings|396593735|0QA396593735#2405014423_13L88808Q1-86564372Q20 | draftkings | Jawhar Jordan | 2+ TDs | over | 0.0778 | 0.0476 | 0.0302 | False | 2026-12-16T09:17:55Z |
