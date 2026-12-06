# Props Pipeline Digest -- 2026-12-06T13:46:54Z

## Run summary
- DraftKings ingestion: 697 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1104 rows (OK)
- Estimation: 1801 rows written (from 1801 ingested rows) -- status breakdown: {'estimated': 820, 'unsupported_market_first_scorer': 486, 'unsupported_stat_type': 370, 'no_player_match': 98, 'insufficient_history': 26, 'no_line_value': 1}
- CLV logging: 2 newly flagged, 0 newly closed, 93 still open (1987 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|18539 | betmgm | Eli Stowers | recs | over | 0.988 | 0.3587 | 0.6292 | False | 2026-12-05T08:08:05Z |
| betmgm|recs|10126 | betmgm | Ameer Abdullah | recs | over | 1.0 | 0.4165 | 0.5835 | False | 2026-12-04T23:25:11Z |
| betmgm|recs|16965 | betmgm | Andrei Iosivas | recs | over | 1.0 | 0.4248 | 0.5752 | False | 2026-12-06T13:47:11Z |
| betmgm|recs|8781 | betmgm | Zach Ertz | recs | over | 0.9948 | 0.4425 | 0.5523 | False | 2026-12-06T01:50:04Z |
| betmgm|recs|18466 | betmgm | Xavier Restrepo | recs | over | 1.0 | 0.4653 | 0.5347 | False | 2026-12-06T01:50:04Z |
| betmgm|recs|11734 | betmgm | David Njoku | recs | over | 0.9993 | 0.4653 | 0.5339 | False | 2026-12-04T23:25:11Z |
| draftkings|393915666|0QA393915666#2387558319_13L88808Q1392422173Q20 | draftkings | Xavier Gipson | Anytime TD Scorer | over | 0.4182 | 0.0556 | 0.3627 | False | 2026-12-02T21:47:28Z |
| betmgm|recs|15280 | betmgm | Elijah Moore | recs | over | 1.0 | 0.6667 | 0.3333 | False | 2026-12-05T08:08:05Z |
| betmgm|anytd|19120 | betmgm | Max Hurleman | anytd | over | 0.3677 | 0.0606 | 0.3071 | False | 2026-12-01T22:55:22Z |
| draftkings|394042760|0QA394042760#2388184720_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.4647 | 0.1667 | 0.2981 | False | 2026-12-02T21:47:28Z |
| draftkings|394016501|0QA394016501#2388088366_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.4379 | 0.1538 | 0.2841 | False | 2026-12-01T22:55:22Z |
| draftkings|393995436|0QA393995436#2388023961_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.6197 | 0.4082 | 0.2115 | False | 2026-12-01T02:44:04Z |
| draftkings|393887428|0QA393887428#2387399328_13L88808Q1-782741055Q20 | draftkings | Kyle McCord | Anytime TD Scorer | over | 0.253 | 0.0526 | 0.2004 | False | 2026-12-04T13:58:32Z |
| draftkings|394016501|0QA394016501#2388088364_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.3667 | 0.1667 | 0.2 | False | 2026-12-01T22:55:22Z |
| draftkings|393915666|0QA393915666#2390343379_13L88808Q1-1746358002Q20 | draftkings | Jameis Winston | Anytime TD Scorer | over | 0.3874 | 0.2041 | 0.1833 | False | 2026-12-04T01:17:22Z |
| draftkings|394260968|0QA394260968#2389237018_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.3297 | 0.1538 | 0.1758 | False | 2026-12-02T21:47:28Z |
| draftkings|394042760|0QA394042760#2388184718_13L88808Q1214033643Q20 | draftkings | Audric Estime | Anytime TD Scorer | over | 0.3455 | 0.1818 | 0.1637 | False | 2026-12-02T21:47:28Z |
| draftkings|394208965|0QA394208965#2388990961_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.252 | 0.0909 | 0.1611 | False | 2026-12-01T02:44:04Z |
| draftkings|393887428|0QA393887428#2387438352_13L88808Q1-188546455Q20 | draftkings | RJ Harvey | Anytime TD Scorer | over | 0.3729 | 0.2128 | 0.1601 | False | 2026-12-04T13:58:32Z |
| draftkings|394050712|0QA394050712#2388219107_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.2704 | 0.1111 | 0.1593 | False | 2026-12-01T22:55:22Z |
| draftkings|393995436|0QA393995436#2388023958_13L88808Q151577722Q20 | draftkings | D'Andre Swift | Anytime TD Scorer | over | 0.6554 | 0.5 | 0.1554 | False | 2026-12-05T08:08:05Z |
| draftkings|394016501|0QA394016501#2388088367_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.2613 | 0.1111 | 0.1502 | False | 2026-12-01T22:55:22Z |
| draftkings|394016501|0QA394016501#2388111720_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5873 | 0.4444 | 0.1428 | False | 2026-12-01T02:44:04Z |
| draftkings|394777715|0QA394777715#2391396161_13L88808Q1-1442390665Q20 | draftkings | Christian McCaffrey | 2+ TDs | over | 0.4225 | 0.2857 | 0.1368 | False | 2026-12-02T21:47:28Z |
| draftkings|393995436|0QA393995436#2388023967_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.6106 | 0.4762 | 0.1344 | False | 2026-12-01T02:44:04Z |
| draftkings|394223159|0QA394223159#2389064148_13L88808Q11455054237Q20 | draftkings | Jahmyr Gibbs | 2+ TDs | over | 0.5643 | 0.4348 | 0.1295 | False | 2026-12-01T22:55:22Z |
| draftkings|393887428|0QA393887428#2387399331_13L88808Q11222312202Q20 | draftkings | Jalen Tolbert | Anytime TD Scorer | over | 0.1675 | 0.0385 | 0.129 | False | 2026-12-04T13:58:32Z |
| draftkings|394260968|0QA394260968#2389237007_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.3297 | 0.2041 | 0.1256 | False | 2026-12-02T21:47:28Z |
| draftkings|393915666|0QA393915666#2387558329_13L88808Q11061966518Q20 | draftkings | Kyle Juszczyk | Anytime TD Scorer | over | 0.2156 | 0.0909 | 0.1247 | False | 2026-12-02T21:47:28Z |
| draftkings|394042760|0QA394042760#2388184721_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3275 | 0.2041 | 0.1235 | False | 2026-12-02T21:47:28Z |
| draftkings|394050712|0QA394050712#2388219104_13L88808Q1-115201972Q20 | draftkings | Van Jefferson | Anytime TD Scorer | over | 0.276 | 0.1538 | 0.1221 | False | 2026-12-01T22:55:22Z |
| draftkings|394233751|0QA394233751#2389122969_13L88808Q1-1865349726Q20 | draftkings | Tee Higgins | 2+ TDs | over | 0.222 | 0.1 | 0.122 | False | 2026-12-01T22:55:22Z |
| draftkings|393915666|0QA393915666#2387558324_13L88808Q1-2099105975Q20 | draftkings | George Kittle | Anytime TD Scorer | over | 0.5455 | 0.4255 | 0.12 | False | 2026-12-01T02:44:04Z |
| draftkings|393915666|0QA393915666#2387558328_13L88808Q1785301666Q20 | draftkings | Demarcus Robinson | Anytime TD Scorer | over | 0.253 | 0.1333 | 0.1196 | False | 2026-12-02T21:47:28Z |
| draftkings|394208965|0QA394208965#2388990998_13L88808Q1-1327690156Q20 | draftkings | Chris Rodriguez Jr. | 2+ TDs | over | 0.2434 | 0.125 | 0.1184 | False | 2026-12-01T02:44:04Z |
| draftkings|394531407|0QA394531407#2390404283_13L88808Q1839820985Q20 | draftkings | Alvin Kamara | 2+ TDs | over | 0.1302 | 0.0152 | 0.115 | False | 2026-12-02T21:47:28Z |
| draftkings|394208965|0QA394208965#2388990960_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2883 | 0.1739 | 0.1144 | False | 2026-12-01T02:44:04Z |
| draftkings|394533714|0QA394533714#2390418610_13L88808Q1-416383636Q20 | draftkings | Bucky Irving | 2+ TDs | over | 0.3785 | 0.2667 | 0.1118 | False | 2026-12-02T21:47:28Z |
| draftkings|393995436|0QA393995436#2388023960_13L88808Q1-848465730Q20 | draftkings | Rome Odunze | Anytime TD Scorer | over | 0.4437 | 0.339 | 0.1047 | False | 2026-12-01T02:44:04Z |
| draftkings|394260968|0QA394260968#2389237023_13L88808Q1-914474805Q20 | draftkings | Jaleel McLaughlin | Anytime TD Scorer | over | 0.1479 | 0.0435 | 0.1044 | False | 2026-12-04T01:17:22Z |
| draftkings|394777715|0QA394777715#2391396162_13L88808Q11108077714Q20 | draftkings | George Kittle | 2+ TDs | over | 0.1871 | 0.0833 | 0.1038 | False | 2026-12-02T21:47:28Z |
| draftkings|393887428|0QA393887428#2387399318_13L88808Q1-577361648Q20 | draftkings | Nate Adkins | Anytime TD Scorer | over | 0.2192 | 0.1176 | 0.1016 | False | 2026-12-04T13:58:32Z |
| draftkings|394233751|0QA394233751#2389122974_13L88808Q1-2014301802Q20 | draftkings | Colbie Young | 2+ TDs | over | 0.1141 | 0.0152 | 0.0989 | False | 2026-12-01T22:55:22Z |
| draftkings|394042760|0QA394042760#2388184740_13L88808Q1957158759Q20 | draftkings | J. Michael Sturdivant | Anytime TD Scorer | over | 0.1605 | 0.0625 | 0.098 | False | 2026-12-02T21:47:28Z |
| draftkings|394777715|0QA394777715#2391395980_13L88808Q1-1677208124Q20 | draftkings | Xavier Gipson | 2+ TDs | over | 0.1031 | 0.0055 | 0.0976 | False | 2026-12-02T21:47:28Z |
| draftkings|393915666|0QA393915666#2387558310_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.3801 | 0.2857 | 0.0944 | False | 2026-12-01T02:44:04Z |
| draftkings|394042760|0QA394042760#2388184722_13L88808Q1873985604Q20 | draftkings | Juwan Johnson | Anytime TD Scorer | over | 0.2592 | 0.1667 | 0.0925 | False | 2026-12-02T21:47:28Z |
| draftkings|393901927|0QA393901927#2387471536_13L88808Q11180641602Q20 | draftkings | Nick Muse | Anytime TD Scorer | over | 0.1575 | 0.0667 | 0.0909 | False | 2026-12-01T22:55:22Z |
| draftkings|393887428|0QA393887428#2387399323_13L88808Q1-1409860376Q20 | draftkings | Greg Dulcich | Anytime TD Scorer | over | 0.2015 | 0.1111 | 0.0904 | False | 2026-12-04T13:58:32Z |
| draftkings|394260968|0QA394260968#2389237015_13L88808Q11240135444Q20 | draftkings | Ladd McConkey | Anytime TD Scorer | over | 0.3544 | 0.274 | 0.0804 | False | 2026-12-02T21:47:28Z |
| draftkings|394050712|0QA394050712#2388219091_13L88808Q1546774868Q20 | draftkings | Calvin Ridley | Anytime TD Scorer | over | 0.171 | 0.0952 | 0.0757 | False | 2026-12-01T22:55:22Z |
| draftkings|394531407|0QA394531407#2390404289_13L88808Q1315364176Q20 | draftkings | Josh Jacobs | 2+ TDs | over | 0.2413 | 0.1667 | 0.0746 | False | 2026-12-02T21:47:28Z |
| draftkings|394042760|0QA394042760#2388184737_13L88808Q1-1213243313Q20 | draftkings | Jordan Love | Anytime TD Scorer | over | 0.1738 | 0.1 | 0.0738 | False | 2026-12-02T21:47:28Z |
| draftkings|393887428|0QA393887428#2387399319_13L88808Q1-1398413387Q20 | draftkings | Adam Trautman | Anytime TD Scorer | over | 0.1783 | 0.1053 | 0.0731 | False | 2026-12-04T13:58:32Z |
| draftkings|394260968|0QA394260968#2389237002_13L88808Q1621783265Q20 | draftkings | Emeka Egbuka | Anytime TD Scorer | over | 0.3918 | 0.3226 | 0.0692 | False | 2026-12-02T21:47:28Z |
| draftkings|393887428|0QA393887428#2387399330_13L88808Q1-533028316Q20 | draftkings | Kevin Coleman Jr. | Anytime TD Scorer | over | 0.1306 | 0.0667 | 0.064 | False | 2026-12-04T13:58:32Z |
| draftkings|394777715|0QA394777715#2392897642_13L88808Q1564357304Q20 | draftkings | Jameis Winston | 2+ TDs | over | 0.0872 | 0.0244 | 0.0628 | False | 2026-12-04T01:17:22Z |
| draftkings|394233751|0QA394233751#2389122972_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0774 | 0.0164 | 0.061 | False | 2026-12-01T22:55:22Z |
| draftkings|393995436|0QA393995436#2390999073_13L88808Q11750193742Q20 | draftkings | Roschon Johnson | Anytime TD Scorer | over | 0.1232 | 0.0625 | 0.0607 | False | 2026-12-02T21:47:28Z |
| draftkings|394016501|0QA394016501#2388088350_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.2015 | 0.1429 | 0.0586 | False | 2026-12-04T23:25:11Z |
| draftkings|394433150|0QA394433150#2389856700_13L88808Q1739390840Q20 | draftkings | Jacory Croskey-Merritt | 2+ TDs | over | 0.2393 | 0.1818 | 0.0575 | False | 2026-12-01T22:55:22Z |
| betmgm|anytd|17830 | betmgm | Joe Milton | anytd | over | 0.3198 | 0.2632 | 0.0567 | False | 2026-12-04T13:58:32Z |
| draftkings|393915666|0QA393915666#2387571468_13L88808Q1-534343686Q20 | draftkings | Theo Johnson | Anytime TD Scorer | over | 0.1335 | 0.0769 | 0.0566 | False | 2026-12-02T21:47:28Z |
| draftkings|394506615|0QA394506615#2390226775_13L88808Q11266037842Q20 | draftkings | RJ Harvey | 2+ TDs | over | 0.0803 | 0.0244 | 0.0559 | False | 2026-12-04T13:58:32Z |
| draftkings|393995436|0QA393995436#2388023974_13L88808Q1-1192653454Q20 | draftkings | Trevor Lawrence | Anytime TD Scorer | over | 0.1978 | 0.1429 | 0.055 | False | 2026-12-01T02:44:04Z |
| draftkings|394208965|0QA394208965#2388990963_13L88808Q1-1587915923Q20 | draftkings | Rome Odunze | 2+ TDs | over | 0.1174 | 0.0625 | 0.0549 | False | 2026-12-01T02:44:04Z |
| draftkings|394531407|0QA394531407#2390404281_13L88808Q11659488704Q20 | draftkings | Audric Estime | 2+ TDs | over | 0.0681 | 0.0196 | 0.0485 | False | 2026-12-02T21:47:28Z |
| draftkings|394533714|0QA394533714#2390418733_13L88808Q1-345614691Q20 | draftkings | Justin Herbert | 2+ TDs | over | 0.0616 | 0.0132 | 0.0484 | False | 2026-12-02T21:47:28Z |
| draftkings|393887428|0QA393887428#2387399314_13L88808Q164075827Q20 | draftkings | Pat Bryant | Anytime TD Scorer | over | 0.2464 | 0.2 | 0.0464 | False | 2026-12-04T13:58:32Z |
| draftkings|393901927|0QA393901927#2387471528_13L88808Q1-1356990742Q20 | draftkings | Charlie Woerner | Anytime TD Scorer | over | 0.15 | 0.1053 | 0.0447 | False | 2026-12-04T23:25:11Z |
| draftkings|394016501|0QA394016501#2388088359_13L88808Q1-1846552455Q20 | draftkings | Mike Gesicki | Anytime TD Scorer | over | 0.2882 | 0.2439 | 0.0443 | False | 2026-12-04T13:58:32Z |
| draftkings|394050712|0QA394050712#2388219087_13L88808Q1-741936383Q20 | draftkings | Elic Ayomanor | Anytime TD Scorer | over | 0.2335 | 0.1905 | 0.043 | False | 2026-12-01T22:55:22Z |
| draftkings|394042760|0QA394042760#2388184725_13L88808Q11438391772Q20 | draftkings | Bryce Lance | Anytime TD Scorer | over | 0.0861 | 0.0435 | 0.0426 | False | 2026-12-06T01:50:04Z |
| draftkings|393915666|0QA393915666#2392978518_13L88808Q11030682857Q20 | draftkings | Jordan Watkins | Anytime TD Scorer | over | 0.1675 | 0.125 | 0.0425 | False | 2026-12-04T01:17:22Z |
| draftkings|393995436|0QA393995436#2388023972_13L88808Q1-271780635Q20 | draftkings | Brian Thomas Jr. | Anytime TD Scorer | over | 0.2847 | 0.2439 | 0.0408 | False | 2026-12-01T02:44:04Z |
| draftkings|394533714|0QA394533714#2390418730_13L88808Q1304906002Q20 | draftkings | Ladd McConkey | 2+ TDs | over | 0.0719 | 0.0323 | 0.0396 | False | 2026-12-04T01:17:22Z |
| draftkings|393915666|0QA393915666#2387558323_13L88808Q11981396460Q20 | draftkings | Kaelon Black | Anytime TD Scorer | over | 0.2062 | 0.1667 | 0.0395 | False | 2026-12-04T01:17:22Z |
| draftkings|394533714|0QA394533714#2390418611_13L88808Q11465714566Q20 | draftkings | Emeka Egbuka | 2+ TDs | over | 0.0894 | 0.05 | 0.0394 | False | 2026-12-02T21:47:28Z |
| betmgm|anytd|17700 | betmgm | Michael Penix | anytd | over | 0.2059 | 0.1667 | 0.0392 | False | 2026-12-04T23:25:11Z |
| draftkings|394042760|0QA394042760#2388184732_13L88808Q1-1411527739Q20 | draftkings | Christian Watson | Anytime TD Scorer | over | 0.472 | 0.4348 | 0.0372 | False | 2026-12-02T21:47:28Z |
| draftkings|394533714|0QA394533714#2390418613_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.0616 | 0.0244 | 0.0372 | False | 2026-12-02T21:47:28Z |
| draftkings|394531407|0QA394531407#2390404280_13L88808Q1-1344177905Q20 | draftkings | Devaughn Vele | 2+ TDs | over | 0.0607 | 0.0244 | 0.0363 | False | 2026-12-02T21:47:28Z |
| draftkings|394777715|0QA394777715#2391395974_13L88808Q1-861767826Q20 | draftkings | Isaiah Likely | 2+ TDs | over | 0.0837 | 0.0476 | 0.036 | False | 2026-12-02T21:47:28Z |
| draftkings|394050712|0QA394050712#2388219090_13L88808Q11550208160Q20 | draftkings | Daniel Bellinger | Anytime TD Scorer | over | 0.1354 | 0.1 | 0.0354 | False | 2026-12-06T13:47:11Z |
| draftkings|394531407|0QA394531407#2390404291_13L88808Q1-1356601652Q20 | draftkings | Christian Watson | 2+ TDs | over | 0.1348 | 0.1 | 0.0348 | False | 2026-12-02T21:47:28Z |
| draftkings|394433150|0QA394433150#2389856707_13L88808Q11585686638Q20 | draftkings | Van Jefferson | 2+ TDs | over | 0.0422 | 0.0083 | 0.0339 | False | 2026-12-04T01:17:22Z |
| draftkings|394016501|0QA394016501#2388088346_13L88808Q1254821704Q20 | draftkings | KC Concepcion | Anytime TD Scorer | over | 0.2709 | 0.2381 | 0.0328 | False | 2026-12-05T08:08:05Z |
| betmgm|anytd|19242 | betmgm | KC Concepcion | anytd | over | 0.2709 | 0.2381 | 0.0328 | False | 2026-12-06T01:50:04Z |
| draftkings|394233751|0QA394233751#2389122976_13L88808Q1992963390Q20 | draftkings | Drew Sample | 2+ TDs | over | 0.0376 | 0.0066 | 0.031 | False | 2026-12-04T01:17:22Z |
| draftkings|394433150|0QA394433150#2389856708_13L88808Q1-1070916110Q20 | draftkings | Ben Sinnott | 2+ TDs | over | 0.0404 | 0.0099 | 0.0305 | False | 2026-12-01T22:55:22Z |
| draftkings|394050712|0QA394050712#2388219096_13L88808Q1968442089Q20 | draftkings | Rachaad White | Anytime TD Scorer | over | 0.173 | 0.1429 | 0.0302 | False | 2026-12-06T01:50:04Z |
| draftkings|394506615|0QA394506615#2390226786_13L88808Q1-1908399554Q20 | draftkings | Kyle McCord | 2+ TDs | over | 0.0351 | 0.005 | 0.0301 | False | 2026-12-04T13:58:32Z |
| draftkings|394016501|0QA394016501#2388088361_13L88808Q1-1404735829Q20 | draftkings | Dohnte Meyers | Anytime TD Scorer | over | 0.1354 | 0.1053 | 0.0301 | False | 2026-12-05T08:08:05Z |
