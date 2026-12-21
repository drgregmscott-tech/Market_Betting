# Props Pipeline Digest -- 2026-12-21T18:02:55Z

## Run summary
- DraftKings ingestion: 439 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 78 rows (OK)
- Estimation: 517 rows written (from 517 ingested rows) -- status breakdown: {'estimated': 285, 'unsupported_market_first_scorer': 150, 'no_player_match': 49, 'unsupported_stat_type': 27, 'insufficient_history': 6}
- CLV logging: 2 newly flagged, 0 newly closed, 68 still open (2361 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|399215848|0QA399215848#2412528872_13L88808Q1401138925Q20 | draftkings | Kayshon Boutte | Anytime TD Scorer | over | 0.4084 | 0.0588 | 0.3496 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412495612_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.459 | 0.1905 | 0.2685 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412510411_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3212 | 0.0667 | 0.2546 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412596417_13L88808Q1-1683593135Q20 | draftkings | Marlin Klein | Anytime TD Scorer | over | 0.3195 | 0.0909 | 0.2286 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519949_13L88808Q1-1213243313Q20 | draftkings | Jordan Love | Anytime TD Scorer | over | 0.3578 | 0.1333 | 0.2245 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412503821_13L88808Q164075827Q20 | draftkings | Pat Bryant | Anytime TD Scorer | over | 0.5507 | 0.3279 | 0.2228 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412496871_13L88808Q1-1604380439Q20 | draftkings | Xavier Smith | Anytime TD Scorer | over | 0.2882 | 0.0769 | 0.2113 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436105_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.3755 | 0.1667 | 0.2088 | False | 2026-12-20T23:46:48Z |
| draftkings|399215848|0QA399215848#2412509733_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.5173 | 0.3125 | 0.2048 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412495217_13L88808Q11896367839Q20 | draftkings | Jaxon Smith-Njigba | Anytime TD Scorer | over | 0.6945 | 0.5 | 0.1945 | False | 2026-12-21T18:03:07Z |
| draftkings|399212766|0QA399212766#2412496510_13L88808Q1491696445Q20 | draftkings | Jaxon Smith-Njigba | 2+ TDs | over | 0.3322 | 0.1538 | 0.1784 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436606_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.3075 | 0.1333 | 0.1742 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436559_13L88808Q1-1828996474Q20 | draftkings | Rhamondre Stevenson | Anytime TD Scorer | over | 0.5265 | 0.3636 | 0.1629 | False | 2026-12-20T23:46:48Z |
| draftkings|399217715|0QA399217715#2412519405_13L88808Q1-1411527739Q20 | draftkings | Christian Watson | Anytime TD Scorer | over | 0.5738 | 0.4167 | 0.1571 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436946_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.2676 | 0.1176 | 0.1499 | False | 2026-12-20T23:46:48Z |
| draftkings|399212785|0QA399212785#2412496979_13L88808Q1-1777326053Q20 | draftkings | Max Klare | Anytime TD Scorer | over | 0.253 | 0.1053 | 0.1477 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436904_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.1813 | 0.0385 | 0.1428 | False | 2026-12-20T23:46:48Z |
| draftkings|399215848|0QA399215848#2412510341_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.3409 | 0.2 | 0.1409 | False | 2026-12-21T05:59:53Z |
| draftkings|399214336|0QA399214336#2412503983_13L88808Q1-833906303Q20 | draftkings | Pat Bryant | 2+ TDs | over | 0.1912 | 0.0556 | 0.1357 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412496412_13L88808Q12008738677Q20 | draftkings | Kyren Williams | Anytime TD Scorer | over | 0.4267 | 0.2941 | 0.1326 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412668931_13L88808Q1-63262818Q20 | draftkings | Tyrell Shavers | Anytime TD Scorer | over | 0.2015 | 0.0714 | 0.1301 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412518410_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.5546 | 0.4348 | 0.1199 | False | 2026-12-21T05:59:53Z |
| draftkings|399217385|0QA399217385#2412518271_13L88808Q1-1356601652Q20 | draftkings | Christian Watson | 2+ TDs | over | 0.2103 | 0.0909 | 0.1194 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412510530_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.1657 | 0.0476 | 0.1181 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412504252_13L88808Q12079458734Q20 | draftkings | Khalil Shakir | Anytime TD Scorer | over | 0.4189 | 0.303 | 0.1159 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404435803_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.4089 | 0.2985 | 0.1104 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436231_13L88808Q1-1195662886Q20 | draftkings | Cyrus Allen | Anytime TD Scorer | over | 0.2635 | 0.1538 | 0.1097 | False | 2026-12-20T23:46:48Z |
| draftkings|399212766|0QA399212766#2412496801_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.1266 | 0.0196 | 0.107 | False | 2026-12-21T05:59:53Z |
| draftkings|397615223|0QA397615223#2404436806_13L88808Q1-1063669179Q20 | draftkings | Rhamondre Stevenson | 2+ TDs | over | 0.1725 | 0.0667 | 0.1059 | False | 2026-12-20T23:46:48Z |
| draftkings|399215848|0QA399215848#2412580195_13L88808Q11627968604Q20 | draftkings | Darius Cooper | Anytime TD Scorer | over | 0.2719 | 0.1667 | 0.1052 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412503904_13L88808Q1-1283460656Q20 | draftkings | Troy Franklin | Anytime TD Scorer | over | 0.1922 | 0.0909 | 0.1013 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412504217_13L88808Q1-2072232579Q20 | draftkings | Keon Coleman | Anytime TD Scorer | over | 0.2802 | 0.1818 | 0.0984 | False | 2026-12-21T05:59:53Z |
| draftkings|399217385|0QA399217385#2412517816_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.1944 | 0.1 | 0.0944 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412518708_13L88808Q11505799344Q20 | draftkings | Caleb Williams | Anytime TD Scorer | over | 0.2676 | 0.1739 | 0.0936 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412528909_13L88808Q1-1010510811Q20 | draftkings | Kayshon Boutte | 2+ TDs | over | 0.0979 | 0.0058 | 0.092 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412518323_13L88808Q151577722Q20 | draftkings | D'Andre Swift | Anytime TD Scorer | over | 0.5661 | 0.4762 | 0.0899 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436763_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.2137 | 0.125 | 0.0887 | False | 2026-12-20T23:46:48Z |
| draftkings|399217385|0QA399217385#2412517790_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2038 | 0.1176 | 0.0862 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519629_13L88808Q11118357375Q20 | draftkings | Chris Brooks | Anytime TD Scorer | over | 0.2059 | 0.125 | 0.0809 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436661_13L88808Q1950577073Q20 | draftkings | Mack Hollins | Anytime TD Scorer | over | 0.2221 | 0.1429 | 0.0792 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404506666_13L88808Q11958986630Q20 | draftkings | Kyle Williams | Anytime TD Scorer | over | 0.116 | 0.0435 | 0.0726 | False | 2026-12-20T23:46:48Z |
| draftkings|399217715|0QA399217715#2412519474_13L88808Q11480921309Q20 | draftkings | Matthew Golden | Anytime TD Scorer | over | 0.4704 | 0.4 | 0.0704 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412575142_13L88808Q1-1719984573Q20 | draftkings | Davante Adams | Anytime TD Scorer | over | 0.4849 | 0.4167 | 0.0682 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519734_13L88808Q1-1306189187Q20 | draftkings | Bo Melton | Anytime TD Scorer | over | 0.1269 | 0.0625 | 0.0644 | False | 2026-12-21T05:59:53Z |
| draftkings|399217385|0QA399217385#2412518959_13L88808Q1-95410103Q20 | draftkings | Jordan Love | 2+ TDs | over | 0.0734 | 0.011 | 0.0624 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412503918_13L88808Q1-577361648Q20 | draftkings | Nate Adkins | Anytime TD Scorer | over | 0.1393 | 0.0769 | 0.0624 | False | 2026-12-21T05:59:53Z |
| draftkings|397615223|0QA397615223#2404436590_13L88808Q11061329834Q20 | draftkings | Emmett Johnson | 2+ TDs | over | 0.0815 | 0.0196 | 0.0619 | False | 2026-12-20T23:46:48Z |
| draftkings|399212766|0QA399212766#2412575215_13L88808Q1273996050Q20 | draftkings | Davante Adams | 2+ TDs | over | 0.1432 | 0.0833 | 0.0598 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519998_13L88808Q1957158759Q20 | draftkings | J. Michael Sturdivant | Anytime TD Scorer | over | 0.0967 | 0.0385 | 0.0582 | False | 2026-12-21T05:59:53Z |
| draftkings|399212766|0QA399212766#2412497066_13L88808Q1-166127884Q20 | draftkings | Kyren Williams | 2+ TDs | over | 0.1078 | 0.05 | 0.0578 | False | 2026-12-21T05:59:53Z |
| draftkings|397615223|0QA397615223#2404436247_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.2734 | 0.2174 | 0.056 | False | 2026-12-20T23:46:48Z |
| draftkings|399214336|0QA399214336#2412504320_13L88808Q1-1360222472Q20 | draftkings | Khalil Shakir | 2+ TDs | over | 0.1035 | 0.0476 | 0.0558 | False | 2026-12-21T05:59:53Z |
| draftkings|399214336|0QA399214336#2412503820_13L88808Q1872485381Q20 | draftkings | Jonah Coleman | 2+ TDs | over | 0.2532 | 0.2 | 0.0532 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412510630_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0582 | 0.0055 | 0.0527 | False | 2026-12-21T05:59:53Z |
| draftkings|397615223|0QA397615223#2404436332_13L88808Q1321951862Q20 | draftkings | Travis Kelce | 2+ TDs | over | 0.0981 | 0.0476 | 0.0505 | False | 2026-12-20T23:46:48Z |
| draftkings|399217385|0QA399217385#2412518316_13L88808Q1905210328Q20 | draftkings | Matthew Golden | 2+ TDs | over | 0.1338 | 0.0833 | 0.0505 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412596425_13L88808Q11568418663Q20 | draftkings | Marlin Klein | 2+ TDs | over | 0.0576 | 0.0083 | 0.0493 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436447_13L88808Q1-985183007Q20 | draftkings | Andrew Armstrong | Anytime TD Scorer | over | 0.0911 | 0.0435 | 0.0477 | False | 2026-12-20T23:46:48Z |
| draftkings|399215848|0QA399215848#2412510406_13L88808Q1-1444150535Q20 | draftkings | Xavier Hutchinson | Anytime TD Scorer | over | 0.235 | 0.1905 | 0.0445 | False | 2026-12-21T18:03:07Z |
| draftkings|399213965|0QA399213965#2412511169_13L88808Q11235745545Q20 | draftkings | Keleki Latu | Anytime TD Scorer | over | 0.0819 | 0.0385 | 0.0434 | False | 2026-12-21T05:59:53Z |
| draftkings|399214336|0QA399214336#2412504238_13L88808Q1503159412Q20 | draftkings | James Cook | 2+ TDs | over | 0.2459 | 0.2041 | 0.0418 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412510620_13L88808Q1-1332651400Q20 | draftkings | Marvin Harrison Jr. | 2+ TDs | over | 0.0661 | 0.0244 | 0.0417 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412528869_13L88808Q1-886948434Q20 | draftkings | Jawhar Jordan | Anytime TD Scorer | over | 0.253 | 0.2128 | 0.0402 | False | 2026-12-21T05:59:53Z |
| draftkings|397615223|0QA397615223#2404436891_13L88808Q1652552487Q20 | draftkings | Romeo Doubs | 2+ TDs | over | 0.0531 | 0.0132 | 0.0399 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404437020_13L88808Q1-1380862881Q20 | draftkings | Lan Larison | Anytime TD Scorer | over | 0.1232 | 0.0833 | 0.0398 | False | 2026-12-20T23:46:48Z |
| draftkings|399212766|0QA399212766#2412497284_13L88808Q1-1231088963Q20 | draftkings | Xavier Smith | 2+ TDs | over | 0.0462 | 0.0066 | 0.0396 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519041_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1535 | 0.1176 | 0.0359 | False | 2026-12-21T05:59:53Z |
| draftkings|397614271|0QA397614271#2404436707_13L88808Q1-205213128Q20 | draftkings | Demario Douglas | Anytime TD Scorer | over | 0.1426 | 0.1111 | 0.0315 | False | 2026-12-20T23:46:48Z |
