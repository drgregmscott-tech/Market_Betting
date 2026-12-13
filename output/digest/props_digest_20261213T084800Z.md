# Props Pipeline Digest -- 2026-12-13T08:48:00Z

## Run summary
- DraftKings ingestion: 702 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1215 rows (OK)
- Estimation: 1917 rows written (from 1917 ingested rows) -- status breakdown: {'estimated': 857, 'unsupported_market_first_scorer': 509, 'unsupported_stat_type': 413, 'no_player_match': 103, 'insufficient_history': 34, 'no_line_value': 1}
- CLV logging: 3 newly flagged, 0 newly closed, 80 still open (2121 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|19352 | betmgm | Marlin Klein | recs | over | 1.0 | 0.396 | 0.604 | False | 2026-12-12T01:44:08Z |
| betmgm|recs|19316 | betmgm | CJ Daniels | recs | over | 0.9931 | 0.6334 | 0.3598 | False | 2026-12-10T08:59:39Z |
| draftkings|396079674|0QA396079674#2397494587_13L88808Q164075827Q20 | draftkings | Pat Bryant | Anytime TD Scorer | over | 0.4831 | 0.1818 | 0.3013 | False | 2026-12-09T18:09:02Z |
| draftkings|396086520|0QA396086520#2397531202_13L88808Q1-1683593135Q20 | draftkings | Marlin Klein | Anytime TD Scorer | over | 0.4224 | 0.1333 | 0.2891 | False | 2026-12-11T06:02:54Z |
| draftkings|396046247|0QA396046247#2397305753_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.3462 | 0.0952 | 0.251 | False | 2026-12-09T02:00:33Z |
| draftkings|396041853|0QA396041853#2397290394_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.389 | 0.1429 | 0.2462 | False | 2026-12-09T18:09:02Z |
| draftkings|396086520|0QA396086520#2397531199_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3212 | 0.0952 | 0.226 | False | 2026-12-11T06:02:54Z |
| draftkings|396046247|0QA396046247#2397305765_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.4701 | 0.2597 | 0.2103 | False | 2026-12-08T15:45:58Z |
| draftkings|396046247|0QA396046247#2397308870_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5873 | 0.3922 | 0.1951 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322081_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.3236 | 0.1429 | 0.1807 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305754_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.2823 | 0.1111 | 0.1712 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494579_13L88808Q153924003Q20 | draftkings | Andrew Beck | Anytime TD Scorer | over | 0.2184 | 0.05 | 0.1684 | False | 2026-12-09T18:09:02Z |
| draftkings|396041853|0QA396041853#2397290395_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.3985 | 0.2326 | 0.1659 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494573_13L88808Q1938922925Q20 | draftkings | Omar Cooper Jr. | Anytime TD Scorer | over | 0.3902 | 0.2273 | 0.1629 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494584_13L88808Q1-188546455Q20 | draftkings | RJ Harvey | Anytime TD Scorer | over | 0.459 | 0.303 | 0.1559 | False | 2026-12-08T15:45:58Z |
| draftkings|396041853|0QA396041853#2397290398_13L88808Q11213714519Q20 | draftkings | Noah Fant | Anytime TD Scorer | over | 0.3001 | 0.1538 | 0.1463 | False | 2026-12-09T18:09:02Z |
| draftkings|396086520|0QA396086520#2397531189_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.2015 | 0.0556 | 0.1459 | False | 2026-12-11T06:02:54Z |
| draftkings|396082047|0QA396082047#2397503349_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.5692 | 0.4255 | 0.1437 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322098_13L88808Q11180641602Q20 | draftkings | Nick Muse | Anytime TD Scorer | over | 0.1575 | 0.0164 | 0.1411 | False | 2026-12-09T02:00:33Z |
| betmgm|anytd|15566 | betmgm | Luke Farrell | anytd | over | 0.1978 | 0.0571 | 0.1407 | False | 2026-12-08T15:45:58Z |
| draftkings|396216911|0QA396216911#2398148689_13L88808Q1-1865349726Q20 | draftkings | Tee Higgins | 2+ TDs | over | 0.222 | 0.0833 | 0.1387 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494577_13L88808Q1433051443Q20 | draftkings | Jeremy Ruckert | Anytime TD Scorer | over | 0.1813 | 0.0435 | 0.1378 | False | 2026-12-09T18:09:02Z |
| draftkings|396082047|0QA396082047#2397503352_13L88808Q11627968604Q20 | draftkings | Darius Cooper | Anytime TD Scorer | over | 0.3184 | 0.1818 | 0.1366 | False | 2026-12-09T18:09:02Z |
| draftkings|396200914|0QA396200914#2398083593_13L88808Q1-833906303Q20 | draftkings | Pat Bryant | 2+ TDs | over | 0.142 | 0.0179 | 0.1242 | False | 2026-12-09T18:09:02Z |
| draftkings|396041853|0QA396041853#2397290380_13L88808Q1294436062Q20 | draftkings | Darren Waller | Anytime TD Scorer | over | 0.3451 | 0.2222 | 0.1229 | False | 2026-12-09T18:09:02Z |
| draftkings|396193901|0QA396193901#2398038948_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.3655 | 0.2532 | 0.1123 | False | 2026-12-08T02:24:14Z |
| draftkings|396201751|0QA396201751#2398088841_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.2064 | 0.0952 | 0.1112 | False | 2026-12-08T15:45:58Z |
| draftkings|396075586|0QA396075586#2397480650_13L88808Q1-782741055Q20 | draftkings | Kyle McCord | Anytime TD Scorer | over | 0.1732 | 0.0667 | 0.1066 | False | 2026-12-13T08:48:13Z |
| draftkings|396216911|0QA396216911#2398148738_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.372 | 0.2667 | 0.1053 | False | 2026-12-08T15:45:58Z |
| draftkings|396086520|0QA396086520#2397531188_13L88808Q1-115201972Q20 | draftkings | Van Jefferson | Anytime TD Scorer | over | 0.2084 | 0.1053 | 0.1031 | False | 2026-12-11T06:02:54Z |
| draftkings|396082047|0QA396082047#2398739961_13L88808Q1-1590192372Q20 | draftkings | Tank Bigsby | Anytime TD Scorer | over | 0.2084 | 0.1053 | 0.1031 | False | 2026-12-13T08:48:13Z |
| draftkings|396041853|0QA396041853#2397290385_13L88808Q1-619052431Q20 | draftkings | Mitchell Evans | Anytime TD Scorer | over | 0.2653 | 0.1667 | 0.0987 | False | 2026-12-09T18:09:02Z |
| draftkings|396216911|0QA396216911#2398148741_13L88808Q11061329834Q20 | draftkings | Emmett Johnson | 2+ TDs | over | 0.1336 | 0.0385 | 0.0951 | False | 2026-12-08T15:45:58Z |
| draftkings|396046247|0QA396046247#2397305755_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.2015 | 0.1111 | 0.0904 | False | 2026-12-08T15:45:58Z |
| draftkings|396202342|0QA396202342#2398091091_13L88808Q11568418663Q20 | draftkings | Marlin Klein | 2+ TDs | over | 0.1054 | 0.0152 | 0.0902 | False | 2026-12-11T06:02:54Z |
| draftkings|396079674|0QA396079674#2397494591_13L88808Q1-577361648Q20 | draftkings | Nate Adkins | Anytime TD Scorer | over | 0.1867 | 0.1 | 0.0867 | False | 2026-12-09T18:09:02Z |
| draftkings|396202342|0QA396202342#2398091015_13L88808Q1739390840Q20 | draftkings | Jacory Croskey-Merritt | 2+ TDs | over | 0.2495 | 0.1667 | 0.0829 | False | 2026-12-11T06:02:54Z |
| draftkings|396072438|0QA396072438#2397466045_13L88808Q1-741936383Q20 | draftkings | Elic Ayomanor | Anytime TD Scorer | over | 0.3462 | 0.2667 | 0.0796 | False | 2026-12-08T15:45:58Z |
| draftkings|396200914|0QA396200914#2398083552_13L88808Q11266037842Q20 | draftkings | RJ Harvey | 2+ TDs | over | 0.1266 | 0.0476 | 0.079 | False | 2026-12-08T15:45:58Z |
| draftkings|396193901|0QA396193901#2398039020_13L88808Q1839820985Q20 | draftkings | Alvin Kamara | 2+ TDs | over | 0.088 | 0.0123 | 0.0757 | False | 2026-12-09T18:09:02Z |
| draftkings|396075586|0QA396075586#2397480646_13L88808Q1895824915Q20 | draftkings | Chris Bell | Anytime TD Scorer | over | 0.1978 | 0.125 | 0.0728 | False | 2026-12-10T08:59:39Z |
| draftkings|396082047|0QA396082047#2397503348_13L88808Q11750821948Q20 | draftkings | Saquon Barkley | Anytime TD Scorer | over | 0.5726 | 0.5 | 0.0726 | False | 2026-12-09T18:09:02Z |
| draftkings|396046247|0QA396046247#2397305769_13L88808Q1-985183007Q20 | draftkings | Andrew Armstrong | Anytime TD Scorer | over | 0.1153 | 0.0435 | 0.0718 | False | 2026-12-08T15:45:58Z |
| draftkings|396079674|0QA396079674#2397494570_13L88808Q1561250129Q20 | draftkings | Adonai Mitchell | Anytime TD Scorer | over | 0.2882 | 0.2174 | 0.0708 | False | 2026-12-09T18:09:02Z |
| draftkings|396050634|0QA396050634#2397322093_13L88808Q1-1356990742Q20 | draftkings | Charlie Woerner | Anytime TD Scorer | over | 0.1091 | 0.0385 | 0.0707 | False | 2026-12-09T02:00:33Z |
| draftkings|396075586|0QA396075586#2397480651_13L88808Q11222312202Q20 | draftkings | Jalen Tolbert | Anytime TD Scorer | over | 0.1232 | 0.0526 | 0.0705 | False | 2026-12-10T08:59:39Z |
| draftkings|396201751|0QA396201751#2398088840_13L88808Q113349962Q20 | draftkings | Saquon Barkley | 2+ TDs | over | 0.2093 | 0.1429 | 0.0664 | False | 2026-12-08T15:45:58Z |
| draftkings|396050634|0QA396050634#2397322076_13L88808Q1254821704Q20 | draftkings | KC Concepcion | Anytime TD Scorer | over | 0.3687 | 0.303 | 0.0657 | False | 2026-12-09T02:00:33Z |
| draftkings|396072438|0QA396072438#2397466034_13L88808Q11283746776Q20 | draftkings | Isaac TeSlaa | Anytime TD Scorer | over | 0.2781 | 0.2128 | 0.0654 | False | 2026-12-09T02:00:33Z |
| draftkings|396193901|0QA396193901#2398039016_13L88808Q1-1344177905Q20 | draftkings | Devaughn Vele | 2+ TDs | over | 0.0927 | 0.0278 | 0.065 | False | 2026-12-09T18:09:02Z |
| betmgm|anytd|19309 | betmgm | Chris Bell | anytd | over | 0.1978 | 0.1333 | 0.0645 | False | 2026-12-09T18:09:02Z |
| draftkings|396075586|0QA396075586#2397480665_13L88808Q11750193742Q20 | draftkings | Roschon Johnson | Anytime TD Scorer | over | 0.0974 | 0.0345 | 0.0629 | False | 2026-12-09T18:09:02Z |
| draftkings|396041853|0QA396041853#2397290396_13L88808Q1873985604Q20 | draftkings | Juwan Johnson | Anytime TD Scorer | over | 0.2148 | 0.1538 | 0.061 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494585_13L88808Q1-1888318124Q20 | draftkings | Evan Engram | Anytime TD Scorer | over | 0.2277 | 0.1667 | 0.061 | False | 2026-12-09T18:09:02Z |
| draftkings|396200914|0QA396200914#2398083584_13L88808Q11556693862Q20 | draftkings | Omar Cooper Jr. | 2+ TDs | over | 0.0886 | 0.0278 | 0.0608 | False | 2026-12-09T18:09:02Z |
| draftkings|396200914|0QA396200914#2398083551_13L88808Q1872485381Q20 | draftkings | Jonah Coleman | 2+ TDs | over | 0.2688 | 0.2083 | 0.0605 | False | 2026-12-08T15:45:58Z |
| draftkings|396216911|0QA396216911#2398148732_13L88808Q1-2014301802Q20 | draftkings | Colbie Young | 2+ TDs | over | 0.0684 | 0.0083 | 0.0601 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305760_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.3613 | 0.3077 | 0.0536 | False | 2026-12-08T15:45:58Z |
| draftkings|396202342|0QA396202342#2398091093_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0582 | 0.0083 | 0.05 | False | 2026-12-11T06:02:54Z |
| betmgm|anytd|19259 | betmgm | Zavion Thomas | anytd | over | 0.1978 | 0.1481 | 0.0497 | False | 2026-12-09T18:09:02Z |
| draftkings|396079674|0QA396079674#2397494574_13L88808Q12123082164Q20 | draftkings | Isaiah Williams | Anytime TD Scorer | over | 0.1401 | 0.0909 | 0.0492 | False | 2026-12-09T18:09:02Z |
| draftkings|396418096|0QA396418096#2398947245_13L88808Q1735393047Q20 | draftkings | Jerry Jeudy | 2+ TDs | over | 0.0591 | 0.0123 | 0.0468 | False | 2026-12-09T02:00:33Z |
| draftkings|396079674|0QA396079674#2397494592_13L88808Q1-1398413387Q20 | draftkings | Adam Trautman | Anytime TD Scorer | over | 0.15 | 0.1053 | 0.0447 | False | 2026-12-09T18:09:02Z |
| draftkings|396075586|0QA396075586#2397480662_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1978 | 0.1538 | 0.044 | False | 2026-12-09T18:09:02Z |
| draftkings|396193901|0QA396193901#2398039008_13L88808Q1637812501Q20 | draftkings | Darren Waller | 2+ TDs | over | 0.0679 | 0.0244 | 0.0435 | False | 2026-12-09T18:09:02Z |
| draftkings|396191617|0QA396191617#2398022031_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2075 | 0.1667 | 0.0408 | False | 2026-12-12T01:44:08Z |
| draftkings|396086520|0QA396086520#2397531197_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.2965 | 0.2564 | 0.0401 | False | 2026-12-11T06:02:54Z |
| draftkings|396082047|0QA396082047#2397503363_13L88808Q11518098280Q20 | draftkings | Anthony Richardson | Anytime TD Scorer | over | 0.3198 | 0.2817 | 0.0381 | False | 2026-12-08T15:45:58Z |
| draftkings|396072438|0QA396072438#2397466050_13L88808Q1546774868Q20 | draftkings | Calvin Ridley | Anytime TD Scorer | over | 0.171 | 0.1333 | 0.0376 | False | 2026-12-09T02:00:33Z |
| draftkings|396201751|0QA396201751#2398088905_13L88808Q1-477962024Q20 | draftkings | Darius Cooper | 2+ TDs | over | 0.0571 | 0.0196 | 0.0375 | False | 2026-12-09T18:09:02Z |
| draftkings|396086520|0QA396086520#2397531185_13L88808Q1968442089Q20 | draftkings | Rachaad White | Anytime TD Scorer | over | 0.1275 | 0.0909 | 0.0366 | False | 2026-12-11T06:02:54Z |
| draftkings|396193901|0QA396193901#2398039018_13L88808Q1669299964Q20 | draftkings | Noah Fant | 2+ TDs | over | 0.0504 | 0.0141 | 0.0363 | False | 2026-12-09T18:09:02Z |
| draftkings|396086520|0QA396086520#2397531196_13L88808Q12038958166Q20 | draftkings | Dalton Schultz | Anytime TD Scorer | over | 0.2353 | 0.2 | 0.0353 | False | 2026-12-13T08:48:13Z |
| draftkings|396216911|0QA396216911#2398148690_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0442 | 0.009 | 0.0352 | False | 2026-12-08T15:45:58Z |
| draftkings|396371471|0QA396371471#2398737406_13L88808Q1-1792365548Q20 | draftkings | Elic Ayomanor | 2+ TDs | over | 0.0684 | 0.0345 | 0.0339 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305748_13L88808Q11111630045Q20 | draftkings | Samaje Perine | Anytime TD Scorer | over | 0.3308 | 0.2985 | 0.0323 | False | 2026-12-08T15:45:58Z |
| draftkings|396191617|0QA396191617#2398022032_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.1653 | 0.1333 | 0.032 | False | 2026-12-10T08:59:39Z |
| draftkings|396075586|0QA396075586#2397480645_13L88808Q1-1409860376Q20 | draftkings | Greg Dulcich | Anytime TD Scorer | over | 0.1567 | 0.125 | 0.0317 | False | 2026-12-10T08:59:39Z |
| draftkings|396418096|0QA396418096#2398947241_13L88808Q1-403159756Q20 | draftkings | KC Concepcion | 2+ TDs | over | 0.0783 | 0.0476 | 0.0307 | False | 2026-12-09T02:00:33Z |
| draftkings|396046247|0QA396046247#2397305747_13L88808Q1-1846552455Q20 | draftkings | Mike Gesicki | Anytime TD Scorer | over | 0.2387 | 0.2083 | 0.0304 | False | 2026-12-09T02:00:33Z |
