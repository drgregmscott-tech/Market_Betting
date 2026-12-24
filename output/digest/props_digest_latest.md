# Props Pipeline Digest -- 2026-12-24T11:48:03Z

## Run summary
- DraftKings ingestion: 690 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1205 rows (OK)
- Estimation: 1895 rows written (from 1895 ingested rows) -- status breakdown: {'estimated': 900, 'unsupported_market_first_scorer': 520, 'unsupported_stat_type': 368, 'no_player_match': 97, 'insufficient_history': 9, 'no_line_value': 1}
- CLV logging: 18 newly flagged, 0 newly closed, 87 still open (2408 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|17916 | betmgm | Jawhar Jordan | recs | over | 1.0 | 0.3528 | 0.6472 | False | 2026-12-24T11:48:17Z |
| betmgm|recs|19278 | betmgm | Max Klare | recs | over | 1.0 | 0.3887 | 0.6113 | False | 2026-12-24T11:48:17Z |
| draftkings|399215848|0QA399215848#2412528872_13L88808Q1401138925Q20 | draftkings | Kayshon Boutte | Anytime TD Scorer | over | 0.4084 | 0.0588 | 0.3496 | False | 2026-12-21T05:59:53Z |
| betmgm|recs|16705 | betmgm | Tank Bigsby | recs | over | 0.9506 | 0.6203 | 0.3303 | False | 2026-12-24T11:48:17Z |
| draftkings|399206004|0QA399206004#2412468974_13L88808Q1-1278315442Q20 | draftkings | Quez Watkins | Anytime TD Scorer | over | 0.3198 | 0.0385 | 0.2814 | False | 2026-12-22T02:17:28Z |
| draftkings|399212785|0QA399212785#2412495612_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.459 | 0.1905 | 0.2685 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412510411_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3212 | 0.0667 | 0.2546 | False | 2026-12-21T05:59:53Z |
| draftkings|399430037|0QA399430037#2413732178_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.4954 | 0.25 | 0.2454 | False | 2026-12-22T11:52:36Z |
| draftkings|399217715|0QA399217715#2412519949_13L88808Q1-1213243313Q20 | draftkings | Jordan Love | Anytime TD Scorer | over | 0.3578 | 0.1333 | 0.2245 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412503821_13L88808Q164075827Q20 | draftkings | Pat Bryant | Anytime TD Scorer | over | 0.5507 | 0.3279 | 0.2228 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412496871_13L88808Q1-1604380439Q20 | draftkings | Xavier Smith | Anytime TD Scorer | over | 0.2882 | 0.0769 | 0.2113 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412509733_13L88808Q1-911882280Q20 | draftkings | DeVonta Smith | Anytime TD Scorer | over | 0.5173 | 0.3125 | 0.2048 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412495217_13L88808Q11896367839Q20 | draftkings | Jaxon Smith-Njigba | Anytime TD Scorer | over | 0.6945 | 0.5 | 0.1945 | False | 2026-12-21T18:03:07Z |
| draftkings|399429860|0QA399429860#2413732117_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4723 | 0.2817 | 0.1906 | False | 2026-12-22T11:52:36Z |
| draftkings|399429860|0QA399429860#2413731953_13L88808Q1-719490824Q20 | draftkings | Tetairoa McMillan | Anytime TD Scorer | over | 0.5937 | 0.4082 | 0.1856 | False | 2026-12-22T11:52:36Z |
| draftkings|399212766|0QA399212766#2412496510_13L88808Q1491696445Q20 | draftkings | Jaxon Smith-Njigba | 2+ TDs | over | 0.3322 | 0.1538 | 0.1784 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414132903_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.3729 | 0.2 | 0.1729 | False | 2026-12-24T11:48:17Z |
| draftkings|399217715|0QA399217715#2412519405_13L88808Q1-1411527739Q20 | draftkings | Christian Watson | Anytime TD Scorer | over | 0.5738 | 0.4167 | 0.1571 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412496979_13L88808Q1-1777326053Q20 | draftkings | Max Klare | Anytime TD Scorer | over | 0.253 | 0.1053 | 0.1477 | False | 2026-12-21T05:59:53Z |
| draftkings|399206004|0QA399206004#2412458698_13L88808Q1-348566577Q20 | draftkings | Seth McGowan | Anytime TD Scorer | over | 0.3687 | 0.2222 | 0.1465 | False | 2026-12-22T02:17:28Z |
| draftkings|399215848|0QA399215848#2412510341_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.3409 | 0.2 | 0.1409 | False | 2026-12-21T05:59:53Z |
| draftkings|399430037|0QA399430037#2413732216_13L88808Q11934492119Q20 | draftkings | Tetairoa McMillan | 2+ TDs | over | 0.2278 | 0.0909 | 0.1369 | False | 2026-12-22T11:52:36Z |
| draftkings|399214336|0QA399214336#2412503983_13L88808Q1-833906303Q20 | draftkings | Pat Bryant | 2+ TDs | over | 0.1912 | 0.0556 | 0.1357 | False | 2026-12-21T05:59:53Z |
| draftkings|399212785|0QA399212785#2412496412_13L88808Q12008738677Q20 | draftkings | Kyren Williams | Anytime TD Scorer | over | 0.4267 | 0.2941 | 0.1326 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414132817_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.1813 | 0.05 | 0.1313 | False | 2026-12-24T11:48:17Z |
| draftkings|399213965|0QA399213965#2412668931_13L88808Q1-63262818Q20 | draftkings | Tyrell Shavers | Anytime TD Scorer | over | 0.2015 | 0.0714 | 0.1301 | False | 2026-12-21T05:59:53Z |
| draftkings|399337041|0QA399337041#2413203200_13L88808Q1711352811Q20 | draftkings | John Bates | Anytime TD Scorer | over | 0.1605 | 0.0345 | 0.1261 | False | 2026-12-22T11:52:36Z |
| draftkings|399429860|0QA399429860#2413732183_13L88808Q1259912862Q20 | draftkings | John Metchie III | Anytime TD Scorer | over | 0.2277 | 0.1053 | 0.1224 | False | 2026-12-22T11:52:36Z |
| draftkings|399217715|0QA399217715#2412518410_13L88808Q1655740791Q20 | draftkings | Kyle Monangai | Anytime TD Scorer | over | 0.5546 | 0.4348 | 0.1199 | False | 2026-12-21T05:59:53Z |
| draftkings|399337041|0QA399337041#2413203201_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.1675 | 0.0476 | 0.1199 | False | 2026-12-22T11:52:36Z |
| draftkings|399217385|0QA399217385#2412518271_13L88808Q1-1356601652Q20 | draftkings | Christian Watson | 2+ TDs | over | 0.2103 | 0.0909 | 0.1194 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414132691_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.3415 | 0.2222 | 0.1193 | False | 2026-12-24T11:48:17Z |
| draftkings|399215950|0QA399215950#2412510530_13L88808Q1126691603Q20 | draftkings | DeVonta Smith | 2+ TDs | over | 0.1657 | 0.0476 | 0.1181 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412504252_13L88808Q12079458734Q20 | draftkings | Khalil Shakir | Anytime TD Scorer | over | 0.4189 | 0.303 | 0.1159 | False | 2026-12-21T05:59:53Z |
| draftkings|399206004|0QA399206004#2412459410_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.3048 | 0.1905 | 0.1143 | False | 2026-12-22T11:52:36Z |
| draftkings|399212766|0QA399212766#2412496801_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.1266 | 0.0196 | 0.107 | False | 2026-12-21T05:59:53Z |
| draftkings|399206004|0QA399206004#2412459447_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2156 | 0.1111 | 0.1045 | False | 2026-12-22T11:52:36Z |
| draftkings|399337041|0QA399337041#2413203192_13L88808Q1-908966819Q20 | draftkings | Antonio Williams | Anytime TD Scorer | over | 0.3023 | 0.2 | 0.1023 | False | 2026-12-22T11:52:36Z |
| draftkings|399213965|0QA399213965#2412503904_13L88808Q1-1283460656Q20 | draftkings | Troy Franklin | Anytime TD Scorer | over | 0.1922 | 0.0909 | 0.1013 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414131345_13L88808Q1561250129Q20 | draftkings | Adonai Mitchell | Anytime TD Scorer | over | 0.3127 | 0.2128 | 0.0999 | False | 2026-12-24T11:48:17Z |
| draftkings|399213965|0QA399213965#2412504217_13L88808Q1-2072232579Q20 | draftkings | Keon Coleman | Anytime TD Scorer | over | 0.2802 | 0.1818 | 0.0984 | False | 2026-12-21T05:59:53Z |
| draftkings|399217385|0QA399217385#2412517816_13L88808Q1902102257Q20 | draftkings | Kyle Monangai | 2+ TDs | over | 0.1944 | 0.1 | 0.0944 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412518708_13L88808Q11505799344Q20 | draftkings | Caleb Williams | Anytime TD Scorer | over | 0.2676 | 0.1739 | 0.0936 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412528909_13L88808Q1-1010510811Q20 | draftkings | Kayshon Boutte | 2+ TDs | over | 0.0979 | 0.0058 | 0.092 | False | 2026-12-21T05:59:53Z |
| draftkings|399430037|0QA399430037#2413732371_13L88808Q1372601323Q20 | draftkings | Tommy Tremble | 2+ TDs | over | 0.135 | 0.0435 | 0.0915 | False | 2026-12-22T11:52:36Z |
| draftkings|399217715|0QA399217715#2412518323_13L88808Q151577722Q20 | draftkings | D'Andre Swift | Anytime TD Scorer | over | 0.5661 | 0.4762 | 0.0899 | False | 2026-12-21T05:59:53Z |
| draftkings|399217385|0QA399217385#2412517790_13L88808Q1-1008695778Q20 | draftkings | D'Andre Swift | 2+ TDs | over | 0.2038 | 0.1176 | 0.0862 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414131633_13L88808Q11061745166Q20 | draftkings | Mason Taylor | Anytime TD Scorer | over | 0.2676 | 0.1818 | 0.0857 | False | 2026-12-24T11:48:17Z |
| draftkings|399217715|0QA399217715#2412519629_13L88808Q11118357375Q20 | draftkings | Chris Brooks | Anytime TD Scorer | over | 0.2059 | 0.125 | 0.0809 | False | 2026-12-21T05:59:53Z |
| betmgm|anytd|16741 | betmgm | Chris Brooks | anytd | over | 0.2059 | 0.1333 | 0.0726 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414131685_13L88808Q1-216139177Q20 | draftkings | Kenyon Sadiq | Anytime TD Scorer | over | 0.2458 | 0.1739 | 0.0719 | False | 2026-12-24T11:48:17Z |
| draftkings|399217715|0QA399217715#2412519474_13L88808Q11480921309Q20 | draftkings | Matthew Golden | Anytime TD Scorer | over | 0.4704 | 0.4 | 0.0704 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412519734_13L88808Q1-1306189187Q20 | draftkings | Bo Melton | Anytime TD Scorer | over | 0.1269 | 0.0625 | 0.0644 | False | 2026-12-21T05:59:53Z |
| draftkings|399429860|0QA399429860#2413731646_13L88808Q11098635253Q20 | draftkings | Max Hurleman | Anytime TD Scorer | over | 0.1306 | 0.0667 | 0.064 | False | 2026-12-22T11:52:36Z |
| draftkings|399217385|0QA399217385#2412518959_13L88808Q1-95410103Q20 | draftkings | Jordan Love | 2+ TDs | over | 0.0734 | 0.011 | 0.0624 | False | 2026-12-21T05:59:53Z |
| draftkings|399213965|0QA399213965#2412503918_13L88808Q1-577361648Q20 | draftkings | Nate Adkins | Anytime TD Scorer | over | 0.1393 | 0.0769 | 0.0624 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414131927_13L88808Q153924003Q20 | draftkings | Andrew Beck | Anytime TD Scorer | over | 0.1441 | 0.0833 | 0.0607 | False | 2026-12-24T11:48:17Z |
| draftkings|399429860|0QA399429860#2413732074_13L88808Q1747326893Q20 | draftkings | Jonathon Brooks | Anytime TD Scorer | over | 0.2015 | 0.1429 | 0.0586 | False | 2026-12-22T11:52:36Z |
| draftkings|399217715|0QA399217715#2412519998_13L88808Q1957158759Q20 | draftkings | J. Michael Sturdivant | Anytime TD Scorer | over | 0.0967 | 0.0385 | 0.0582 | False | 2026-12-21T05:59:53Z |
| draftkings|399212766|0QA399212766#2412497066_13L88808Q1-166127884Q20 | draftkings | Kyren Williams | 2+ TDs | over | 0.1078 | 0.05 | 0.0578 | False | 2026-12-21T05:59:53Z |
| draftkings|399214336|0QA399214336#2412504320_13L88808Q1-1360222472Q20 | draftkings | Khalil Shakir | 2+ TDs | over | 0.1035 | 0.0476 | 0.0558 | False | 2026-12-21T05:59:53Z |
| draftkings|399337041|0QA399337041#2413203172_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.1175 | 0.0625 | 0.055 | False | 2026-12-22T11:52:36Z |
| draftkings|399206054|0QA399206054#2412469015_13L88808Q11759502867Q20 | draftkings | Quez Watkins | 2+ TDs | over | 0.0577 | 0.004 | 0.0537 | False | 2026-12-22T02:17:28Z |
| draftkings|399214336|0QA399214336#2412503820_13L88808Q1872485381Q20 | draftkings | Jonah Coleman | 2+ TDs | over | 0.2532 | 0.2 | 0.0532 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412510630_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0582 | 0.0055 | 0.0527 | False | 2026-12-21T05:59:53Z |
| draftkings|399496749|0QA399496749#2414133450_13L88808Q1-781410997Q20 | draftkings | Eli Raridon | 2+ TDs | over | 0.0803 | 0.0278 | 0.0525 | False | 2026-12-24T11:48:17Z |
| draftkings|399217715|0QA399217715#2412518477_13L88808Q12086988331Q20 | draftkings | Luther Burden III | Anytime TD Scorer | over | 0.4021 | 0.3509 | 0.0512 | False | 2026-12-24T11:48:17Z |
| draftkings|399217385|0QA399217385#2412518316_13L88808Q1905210328Q20 | draftkings | Matthew Golden | 2+ TDs | over | 0.1338 | 0.0833 | 0.0505 | False | 2026-12-21T05:59:53Z |
| draftkings|399496200|0QA399496200#2414131858_13L88808Q1433051443Q20 | draftkings | Jeremy Ruckert | Anytime TD Scorer | over | 0.1054 | 0.0556 | 0.0499 | False | 2026-12-24T11:48:17Z |
| draftkings|399206054|0QA399206054#2412458955_13L88808Q1-472168960Q20 | draftkings | Seth McGowan | 2+ TDs | over | 0.0783 | 0.0323 | 0.0461 | False | 2026-12-22T02:17:28Z |
| draftkings|399206004|0QA399206004#2412459480_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.1402 | 0.0952 | 0.045 | False | 2026-12-22T11:52:36Z |
| draftkings|399215848|0QA399215848#2412510406_13L88808Q1-1444150535Q20 | draftkings | Xavier Hutchinson | Anytime TD Scorer | over | 0.235 | 0.1905 | 0.0445 | False | 2026-12-21T18:03:07Z |
| draftkings|399496200|0QA399496200#2414131550_13L88808Q1938922925Q20 | draftkings | Omar Cooper Jr. | Anytime TD Scorer | over | 0.2341 | 0.1905 | 0.0436 | False | 2026-12-24T11:48:17Z |
| draftkings|399213965|0QA399213965#2412511169_13L88808Q11235745545Q20 | draftkings | Keleki Latu | Anytime TD Scorer | over | 0.0819 | 0.0385 | 0.0434 | False | 2026-12-21T05:59:53Z |
| draftkings|399429860|0QA399429860#2413731242_13L88808Q11402568200Q20 | draftkings | Pat Freiermuth | Anytime TD Scorer | over | 0.2953 | 0.2532 | 0.0421 | False | 2026-12-22T11:52:36Z |
| draftkings|399214336|0QA399214336#2412504238_13L88808Q1503159412Q20 | draftkings | James Cook | 2+ TDs | over | 0.2459 | 0.2041 | 0.0418 | False | 2026-12-21T05:59:53Z |
| draftkings|399215950|0QA399215950#2412510620_13L88808Q1-1332651400Q20 | draftkings | Marvin Harrison Jr. | 2+ TDs | over | 0.0661 | 0.0244 | 0.0417 | False | 2026-12-21T05:59:53Z |
| draftkings|399215848|0QA399215848#2412528869_13L88808Q1-886948434Q20 | draftkings | Jawhar Jordan | Anytime TD Scorer | over | 0.253 | 0.2128 | 0.0402 | False | 2026-12-21T05:59:53Z |
| draftkings|399212766|0QA399212766#2412497284_13L88808Q1-1231088963Q20 | draftkings | Xavier Smith | 2+ TDs | over | 0.0462 | 0.0066 | 0.0396 | False | 2026-12-21T05:59:53Z |
| draftkings|399496749|0QA399496749#2414133365_13L88808Q11740203848Q20 | draftkings | Hunter Henry | 2+ TDs | over | 0.0664 | 0.0278 | 0.0386 | False | 2026-12-24T11:48:17Z |
| draftkings|399496200|0QA399496200#2414132396_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.2028 | 0.1667 | 0.0361 | False | 2026-12-24T11:48:17Z |
| draftkings|399217715|0QA399217715#2412519041_13L88808Q1266242460Q20 | draftkings | Zavion Thomas | Anytime TD Scorer | over | 0.1535 | 0.1176 | 0.0359 | False | 2026-12-21T05:59:53Z |
| draftkings|399217715|0QA399217715#2412536395_13L88808Q1-135035926Q20 | draftkings | MarShawn Lloyd | Anytime TD Scorer | over | 0.1393 | 0.1053 | 0.034 | False | 2026-12-22T19:31:57Z |
| draftkings|399337041|0QA399337041#2413203199_13L88808Q1-115201972Q20 | draftkings | Van Jefferson | Anytime TD Scorer | over | 0.116 | 0.0833 | 0.0327 | False | 2026-12-22T19:31:57Z |
| draftkings|399217385|0QA399217385#2412517819_13L88808Q1422541123Q20 | draftkings | Luther Burden III | 2+ TDs | over | 0.0946 | 0.0625 | 0.0321 | False | 2026-12-24T11:48:17Z |
| draftkings|399496749|0QA399496749#2414132472_13L88808Q1260682907Q20 | draftkings | Adonai Mitchell | 2+ TDs | over | 0.055 | 0.0244 | 0.0306 | False | 2026-12-24T11:48:17Z |
| draftkings|399206054|0QA399206054#2412459592_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0521 | 0.0217 | 0.0303 | False | 2026-12-22T11:52:36Z |
