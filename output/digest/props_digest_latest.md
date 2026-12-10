# Props Pipeline Digest -- 2026-12-10T08:59:24Z

## Run summary
- DraftKings ingestion: 667 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1047 rows (OK)
- Estimation: 1714 rows written (from 1714 ingested rows) -- status breakdown: {'estimated': 822, 'unsupported_market_first_scorer': 499, 'unsupported_stat_type': 292, 'no_player_match': 87, 'insufficient_history': 13, 'no_line_value': 1}
- CLV logging: 6 newly flagged, 0 newly closed, 84 still open (2104 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|19316 | betmgm | CJ Daniels | recs | over | 0.9931 | 0.6334 | 0.3598 | False | 2026-12-10T08:59:39Z |
| draftkings|396079674|0QA396079674#2397494587_13L88808Q164075827Q20 | draftkings | Pat Bryant | Anytime TD Scorer | over | 0.4831 | 0.1818 | 0.3013 | False | 2026-12-09T18:09:02Z |
| draftkings|396046247|0QA396046247#2397305753_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.3462 | 0.0952 | 0.251 | False | 2026-12-09T02:00:33Z |
| draftkings|396041853|0QA396041853#2397290394_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.389 | 0.1429 | 0.2462 | False | 2026-12-09T18:09:02Z |
| draftkings|396046247|0QA396046247#2397305765_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.4701 | 0.2597 | 0.2103 | False | 2026-12-08T15:45:58Z |
| draftkings|395931190|0QA395931190#2396730324_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.3683 | 0.1667 | 0.2016 | False | 2026-12-07T08:41:00Z |
| draftkings|396046247|0QA396046247#2397308870_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5873 | 0.3922 | 0.1951 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322081_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.3236 | 0.1429 | 0.1807 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305754_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.2823 | 0.1111 | 0.1712 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494579_13L88808Q153924003Q20 | draftkings | Andrew Beck | Anytime TD Scorer | over | 0.2184 | 0.05 | 0.1684 | False | 2026-12-09T18:09:02Z |
| draftkings|395931190|0QA395931190#2396730330_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.2103 | 0.0435 | 0.1668 | False | 2026-12-07T08:41:00Z |
| draftkings|396041853|0QA396041853#2397290395_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3985 | 0.2326 | 0.1659 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494573_13L88808Q1938922925Q20 | draftkings | Omar Cooper Jr. | Anytime TD Scorer | over | 0.3902 | 0.2273 | 0.1629 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494584_13L88808Q1-188546455Q20 | draftkings | RJ Harvey | Anytime TD Scorer | over | 0.459 | 0.303 | 0.1559 | False | 2026-12-08T15:45:58Z |
| draftkings|396041853|0QA396041853#2397290398_13L88808Q11213714519Q20 | draftkings | Noah Fant | Anytime TD Scorer | over | 0.3001 | 0.1538 | 0.1463 | False | 2026-12-09T18:09:02Z |
| draftkings|396082047|0QA396082047#2397503349_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.5692 | 0.4255 | 0.1437 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322098_13L88808Q11180641602Q20 | draftkings | Nick Muse | Anytime TD Scorer | over | 0.1575 | 0.0164 | 0.1411 | False | 2026-12-09T02:00:33Z |
| betmgm|anytd|15566 | betmgm | Luke Farrell | anytd | over | 0.1978 | 0.0571 | 0.1407 | False | 2026-12-08T15:45:58Z |
| draftkings|396216911|0QA396216911#2398148689_13L88808Q1-1865349726Q20 | draftkings | Tee Higgins | 2+ TDs | over | 0.222 | 0.0833 | 0.1387 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494577_13L88808Q1433051443Q20 | draftkings | Jeremy Ruckert | Anytime TD Scorer | over | 0.1813 | 0.0435 | 0.1378 | False | 2026-12-09T18:09:02Z |
| draftkings|396082047|0QA396082047#2397503352_13L88808Q11627968604Q20 | draftkings | Darius Cooper | Anytime TD Scorer | over | 0.3184 | 0.1818 | 0.1366 | False | 2026-12-09T18:09:02Z |
| draftkings|395931190|0QA395931190#2396730332_13L88808Q1-1380862881Q20 | draftkings | Lan Larison | Anytime TD Scorer | over | 0.1675 | 0.0345 | 0.133 | False | 2026-12-07T08:41:00Z |
| draftkings|396200914|0QA396200914#2398083593_13L88808Q1-833906303Q20 | draftkings | Pat Bryant | 2+ TDs | over | 0.142 | 0.0179 | 0.1242 | False | 2026-12-09T18:09:02Z |
| draftkings|396041853|0QA396041853#2397290380_13L88808Q1294436062Q20 | draftkings | Darren Waller | Anytime TD Scorer | over | 0.3451 | 0.2222 | 0.1229 | False | 2026-12-09T18:09:02Z |
| draftkings|395931190|0QA395931190#2396730321_13L88808Q1-1828996474Q20 | draftkings | Rhamondre Stevenson | Anytime TD Scorer | over | 0.5907 | 0.4762 | 0.1145 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730323_13L88808Q1950577073Q20 | draftkings | Mack Hollins | Anytime TD Scorer | over | 0.2666 | 0.1538 | 0.1127 | False | 2026-12-07T08:41:00Z |
| draftkings|396193901|0QA396193901#2398038948_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.3655 | 0.2532 | 0.1123 | False | 2026-12-08T02:24:14Z |
| draftkings|396201751|0QA396201751#2398088841_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.2064 | 0.0952 | 0.1112 | False | 2026-12-08T15:45:58Z |
| draftkings|395961976|0QA395961976#2396893517_13L88808Q1-1063669179Q20 | draftkings | Rhamondre Stevenson | 2+ TDs | over | 0.2251 | 0.1176 | 0.1074 | False | 2026-12-07T08:41:00Z |
| draftkings|396216911|0QA396216911#2398148738_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.372 | 0.2667 | 0.1053 | False | 2026-12-08T15:45:58Z |
| draftkings|395931190|0QA395931190#2396730345_13L88808Q1-1841072915Q20 | draftkings | Gavin Bartholomew | Anytime TD Scorer | over | 0.1675 | 0.0625 | 0.105 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730329_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.2676 | 0.1667 | 0.1009 | False | 2026-12-07T08:41:00Z |
| draftkings|396041853|0QA396041853#2397290385_13L88808Q1-619052431Q20 | draftkings | Mitchell Evans | Anytime TD Scorer | over | 0.2653 | 0.1667 | 0.0987 | False | 2026-12-09T18:09:02Z |
| draftkings|396216911|0QA396216911#2398148741_13L88808Q11061329834Q20 | draftkings | Emmett Johnson | 2+ TDs | over | 0.1336 | 0.0385 | 0.0951 | False | 2026-12-08T15:45:58Z |
| draftkings|395931190|0QA395931190#2396730338_13L88808Q12135347711Q20 | draftkings | Aaron Jones | Anytime TD Scorer | over | 0.5084 | 0.4167 | 0.0917 | False | 2026-12-07T08:41:00Z |
| draftkings|396046247|0QA396046247#2397305755_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.2015 | 0.1111 | 0.0904 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494591_13L88808Q1-577361648Q20 | draftkings | Nate Adkins | Anytime TD Scorer | over | 0.1867 | 0.1 | 0.0867 | False | 2026-12-09T18:09:02Z |
| draftkings|396082047|0QA396082047#2397503371_13L88808Q1-348566577Q20 | draftkings | Seth McGowan | Anytime TD Scorer | over | 0.2709 | 0.1905 | 0.0804 | False | 2026-12-09T18:09:02Z |
| draftkings|396072438|0QA396072438#2397466045_13L88808Q1-741936383Q20 | draftkings | Elic Ayomanor | Anytime TD Scorer | over | 0.3462 | 0.2667 | 0.0796 | False | 2026-12-08T15:45:58Z |
| draftkings|396200914|0QA396200914#2398083552_13L88808Q11266037842Q20 | draftkings | RJ Harvey | 2+ TDs | over | 0.1266 | 0.0476 | 0.079 | False | 2026-12-08T15:45:58Z |
| draftkings|396193901|0QA396193901#2398039020_13L88808Q1839820985Q20 | draftkings | Alvin Kamara | 2+ TDs | over | 0.088 | 0.0123 | 0.0757 | False | 2026-12-09T18:09:02Z |
| draftkings|396075586|0QA396075586#2397480646_13L88808Q1895824915Q20 | draftkings | Chris Bell | Anytime TD Scorer | over | 0.1978 | 0.125 | 0.0728 | False | 2026-12-10T08:59:39Z |
| draftkings|396082047|0QA396082047#2397503348_13L88808Q11750821948Q20 | draftkings | Saquon Barkley | Anytime TD Scorer | over | 0.5726 | 0.5 | 0.0726 | False | 2026-12-09T18:09:02Z |
| draftkings|396046247|0QA396046247#2397305769_13L88808Q1-985183007Q20 | draftkings | Andrew Armstrong | Anytime TD Scorer | over | 0.1153 | 0.0435 | 0.0718 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494570_13L88808Q1561250129Q20 | draftkings | Adonai Mitchell | Anytime TD Scorer | over | 0.2882 | 0.2174 | 0.0708 | False | 2026-12-09T18:09:02Z |
| draftkings|396050634|0QA396050634#2397322093_13L88808Q1-1356990742Q20 | draftkings | Charlie Woerner | Anytime TD Scorer | over | 0.1091 | 0.0385 | 0.0707 | False | 2026-12-09T02:00:33Z |
| draftkings|396075586|0QA396075586#2397480651_13L88808Q11222312202Q20 | draftkings | Jalen Tolbert | Anytime TD Scorer | over | 0.1232 | 0.0526 | 0.0705 | False | 2026-12-10T08:59:39Z |
| draftkings|395931190|0QA395931190#2396730326_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.2592 | 0.1905 | 0.0687 | False | 2026-12-07T08:41:00Z |
| draftkings|395961976|0QA395961976#2396893576_13L88808Q1-1688946076Q20 | draftkings | Aaron Jones | 2+ TDs | over | 0.1593 | 0.0909 | 0.0684 | False | 2026-12-07T08:41:00Z |
| draftkings|396201751|0QA396201751#2398088840_13L88808Q113349962Q20 | draftkings | Saquon Barkley | 2+ TDs | over | 0.2093 | 0.1429 | 0.0664 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322076_13L88808Q1254821704Q20 | draftkings | KC Concepcion | Anytime TD Scorer | over | 0.3687 | 0.303 | 0.0657 | False | 2026-12-09T02:00:33Z |
| draftkings|396072438|0QA396072438#2397466034_13L88808Q11283746776Q20 | draftkings | Isaac TeSlaa | Anytime TD Scorer | over | 0.2781 | 0.2128 | 0.0654 | False | 2026-12-09T02:00:33Z |
| draftkings|396193901|0QA396193901#2398039016_13L88808Q1-1344177905Q20 | draftkings | Devaughn Vele | 2+ TDs | over | 0.0927 | 0.0278 | 0.065 | False | 2026-12-09T18:09:02Z |
| betmgm|anytd|19309 | betmgm | Chris Bell | anytd | over | 0.1978 | 0.1333 | 0.0645 | False | 2026-12-09T18:09:02Z |
| draftkings|396075586|0QA396075586#2397480665_13L88808Q11750193742Q20 | draftkings | Roschon Johnson | Anytime TD Scorer | over | 0.0974 | 0.0345 | 0.0629 | False | 2026-12-09T18:09:02Z |
| draftkings|395961976|0QA395961976#2396893523_13L88808Q1652552487Q20 | draftkings | Romeo Doubs | 2+ TDs | over | 0.0781 | 0.0164 | 0.0617 | False | 2026-12-07T08:41:00Z |
| draftkings|396079674|0QA396079674#2397494585_13L88808Q1-1888318124Q20 | draftkings | Evan Engram | Anytime TD Scorer | over | 0.2277 | 0.1667 | 0.061 | False | 2026-12-09T18:09:02Z |
| draftkings|396041853|0QA396041853#2397290396_13L88808Q1873985604Q20 | draftkings | Juwan Johnson | Anytime TD Scorer | over | 0.2148 | 0.1538 | 0.061 | False | 2026-12-09T18:09:02Z |
| draftkings|396200914|0QA396200914#2398083584_13L88808Q11556693862Q20 | draftkings | Omar Cooper Jr. | 2+ TDs | over | 0.0886 | 0.0278 | 0.0608 | False | 2026-12-09T18:09:02Z |
| draftkings|396200914|0QA396200914#2398083551_13L88808Q1872485381Q20 | draftkings | Jonah Coleman | 2+ TDs | over | 0.2688 | 0.2083 | 0.0605 | False | 2026-12-08T15:45:58Z |
| draftkings|396216911|0QA396216911#2398148732_13L88808Q1-2014301802Q20 | draftkings | Colbie Young | 2+ TDs | over | 0.0684 | 0.0083 | 0.0601 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305760_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.3613 | 0.3077 | 0.0536 | False | 2026-12-08T15:45:58Z |
| betmgm|anytd|19259 | betmgm | Zavion Thomas | anytd | over | 0.1978 | 0.1481 | 0.0497 | False | 2026-12-09T18:09:02Z |
| draftkings|395931190|0QA395931190#2396730328_13L88808Q11958986630Q20 | draftkings | Kyle Williams | Anytime TD Scorer | over | 0.116 | 0.0667 | 0.0494 | False | 2026-12-07T08:41:00Z |
| draftkings|396079674|0QA396079674#2397494574_13L88808Q12123082164Q20 | draftkings | Isaiah Williams | Anytime TD Scorer | over | 0.1401 | 0.0909 | 0.0492 | False | 2026-12-09T18:09:02Z |
| draftkings|396418096|0QA396418096#2398947245_13L88808Q1735393047Q20 | draftkings | Jerry Jeudy | 2+ TDs | over | 0.0591 | 0.0123 | 0.0468 | False | 2026-12-09T02:00:33Z |
| draftkings|396079674|0QA396079674#2397494592_13L88808Q1-1398413387Q20 | draftkings | Adam Trautman | Anytime TD Scorer | over | 0.15 | 0.1053 | 0.0447 | False | 2026-12-09T18:09:02Z |
| draftkings|395931190|0QA395931190#2396730344_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.1393 | 0.0952 | 0.0441 | False | 2026-12-07T08:41:00Z |
| draftkings|396075586|0QA396075586#2397480662_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1978 | 0.1538 | 0.044 | False | 2026-12-09T18:09:02Z |
| draftkings|396193901|0QA396193901#2398039008_13L88808Q1637812501Q20 | draftkings | Darren Waller | 2+ TDs | over | 0.0679 | 0.0244 | 0.0435 | False | 2026-12-09T18:09:02Z |
| draftkings|396082047|0QA396082047#2397503363_13L88808Q11518098280Q20 | draftkings | Anthony Richardson | Anytime TD Scorer | over | 0.3198 | 0.2817 | 0.0381 | False | 2026-12-08T15:45:58Z |
| draftkings|396072438|0QA396072438#2397466050_13L88808Q1546774868Q20 | draftkings | Calvin Ridley | Anytime TD Scorer | over | 0.171 | 0.1333 | 0.0376 | False | 2026-12-09T02:00:33Z |
| draftkings|396201751|0QA396201751#2398088905_13L88808Q1-477962024Q20 | draftkings | Darius Cooper | 2+ TDs | over | 0.0571 | 0.0196 | 0.0375 | False | 2026-12-09T18:09:02Z |
| draftkings|396193901|0QA396193901#2398039018_13L88808Q1669299964Q20 | draftkings | Noah Fant | 2+ TDs | over | 0.0504 | 0.0141 | 0.0363 | False | 2026-12-09T18:09:02Z |
| draftkings|396216911|0QA396216911#2398148690_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0442 | 0.009 | 0.0352 | False | 2026-12-08T15:45:58Z |
| draftkings|396371471|0QA396371471#2398737406_13L88808Q1-1792365548Q20 | draftkings | Elic Ayomanor | 2+ TDs | over | 0.0684 | 0.0345 | 0.0339 | False | 2026-12-09T02:00:33Z |
| draftkings|395931190|0QA395931190#2396730347_13L88808Q1877705888Q20 | draftkings | Kirk Cousins | Anytime TD Scorer | over | 0.1103 | 0.0769 | 0.0334 | False | 2026-12-08T02:24:14Z |
| draftkings|395931190|0QA395931190#2396730325_13L88808Q1-205213128Q20 | draftkings | Demario Douglas | Anytime TD Scorer | over | 0.1867 | 0.1538 | 0.0329 | False | 2026-12-07T08:41:00Z |
| draftkings|396201751|0QA396201751#2398088915_13L88808Q1-472168960Q20 | draftkings | Seth McGowan | 2+ TDs | over | 0.0405 | 0.0076 | 0.0329 | False | 2026-12-10T08:59:39Z |
| draftkings|396046247|0QA396046247#2397305748_13L88808Q11111630045Q20 | draftkings | Samaje Perine | Anytime TD Scorer | over | 0.3308 | 0.2985 | 0.0323 | False | 2026-12-08T15:45:58Z |
| draftkings|396191617|0QA396191617#2398022032_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.1653 | 0.1333 | 0.032 | False | 2026-12-10T08:59:39Z |
| draftkings|396075586|0QA396075586#2397480645_13L88808Q1-1409860376Q20 | draftkings | Greg Dulcich | Anytime TD Scorer | over | 0.1567 | 0.125 | 0.0317 | False | 2026-12-10T08:59:39Z |
| draftkings|396418096|0QA396418096#2398947241_13L88808Q1-403159756Q20 | draftkings | KC Concepcion | 2+ TDs | over | 0.0783 | 0.0476 | 0.0307 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305747_13L88808Q1-1846552455Q20 | draftkings | Mike Gesicki | Anytime TD Scorer | over | 0.2387 | 0.2083 | 0.0304 | False | 2026-12-09T02:00:33Z |
