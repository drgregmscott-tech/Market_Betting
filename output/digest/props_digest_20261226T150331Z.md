# Props Pipeline Digest -- 2026-12-26T15:03:31Z

## Run summary
- DraftKings ingestion: 687 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 921 rows (OK)
- Estimation: 1608 rows written (from 1608 ingested rows) -- status breakdown: {'estimated': 750, 'unsupported_market_first_scorer': 438, 'unsupported_stat_type': 304, 'no_player_match': 109, 'insufficient_history': 6, 'no_line_value': 1}
- CLV logging: 1 newly flagged, 0 newly closed, 59 still open (2434 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|20040 | betmgm | Jaden Bradley | recs | over | 1.0 | 0.3528 | 0.6472 | False | 2026-12-26T15:03:45Z |
| betmgm|recs|19310 | betmgm | Elijah Sarratt | recs | over | 0.9821 | 0.3887 | 0.5934 | False | 2026-12-26T06:22:55Z |
| draftkings|399424008|0QA399424008#2413687385_13L88808Q1-554609962Q20 | draftkings | Reggie Virgil | Anytime TD Scorer | over | 0.5157 | 0.1739 | 0.3418 | False | 2026-12-26T06:22:55Z |
| draftkings|399339348|0QA399339348#2413211619_13L88808Q1-286456608Q20 | draftkings | Raheim Sanders | Anytime TD Scorer | over | 0.4466 | 0.1176 | 0.3289 | False | 2026-12-25T11:42:38Z |
| draftkings|399206004|0QA399206004#2412468974_13L88808Q1-1278315442Q20 | draftkings | Quez Watkins | Anytime TD Scorer | over | 0.3198 | 0.0385 | 0.2814 | False | 2026-12-22T02:17:28Z |
| draftkings|399430037|0QA399430037#2413732178_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.4954 | 0.25 | 0.2454 | False | 2026-12-22T11:52:36Z |
| draftkings|399429860|0QA399429860#2413732117_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4723 | 0.2817 | 0.1906 | False | 2026-12-22T11:52:36Z |
| draftkings|399429860|0QA399429860#2413731953_13L88808Q1-719490824Q20 | draftkings | Tetairoa McMillan | Anytime TD Scorer | over | 0.5937 | 0.4082 | 0.1856 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414132903_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.3729 | 0.2 | 0.1729 | False | 2026-12-24T11:48:17Z |
| draftkings|399424008|0QA399424008#2413685981_13L88808Q1214033643Q20 | draftkings | Audric Estime | Anytime TD Scorer | over | 0.4704 | 0.2985 | 0.1719 | False | 2026-12-26T06:22:55Z |
| draftkings|399424008|0QA399424008#2413686414_13L88808Q1-1141837290Q20 | draftkings | Spencer Rattler | Anytime TD Scorer | over | 0.4065 | 0.2532 | 0.1533 | False | 2026-12-26T06:22:55Z |
| draftkings|399423950|0QA399423950#2413687605_13L88808Q11017267682Q20 | draftkings | Reggie Virgil | 2+ TDs | over | 0.1645 | 0.0164 | 0.1481 | False | 2026-12-26T06:22:55Z |
| draftkings|399206004|0QA399206004#2412458698_13L88808Q1-348566577Q20 | draftkings | Seth McGowan | Anytime TD Scorer | over | 0.3687 | 0.2222 | 0.1465 | False | 2026-12-22T02:17:28Z |
| draftkings|399430037|0QA399430037#2413732216_13L88808Q11934492119Q20 | draftkings | Tetairoa McMillan | 2+ TDs | over | 0.2278 | 0.0909 | 0.1369 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414132817_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.1813 | 0.05 | 0.1313 | False | 2026-12-24T11:48:17Z |
| draftkings|399337041|0QA399337041#2413203200_13L88808Q1711352811Q20 | draftkings | John Bates | Anytime TD Scorer | over | 0.1605 | 0.0345 | 0.1261 | False | 2026-12-22T11:52:36Z |
| draftkings|399429860|0QA399429860#2413732183_13L88808Q1259912862Q20 | draftkings | John Metchie III | Anytime TD Scorer | over | 0.2277 | 0.1053 | 0.1224 | False | 2026-12-22T11:52:36Z |
| draftkings|399211127|0QA399211127#2412489553_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.4068 | 0.2857 | 0.1211 | False | 2026-12-26T06:22:55Z |
| draftkings|399337041|0QA399337041#2413203201_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.1675 | 0.0476 | 0.1199 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414132691_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.3415 | 0.2222 | 0.1193 | False | 2026-12-24T11:48:17Z |
| draftkings|399206004|0QA399206004#2412459410_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.3048 | 0.1905 | 0.1143 | False | 2026-12-22T11:52:36Z |
| draftkings|399424008|0QA399424008#2413686172_13L88808Q11055160431Q20 | draftkings | Alvin Kamara | Anytime TD Scorer | over | 0.2372 | 0.125 | 0.1122 | False | 2026-12-26T06:22:55Z |
| draftkings|399339639|0QA399339639#2413214193_13L88808Q1421377855Q20 | draftkings | Raheim Sanders | 2+ TDs | over | 0.1192 | 0.011 | 0.1082 | False | 2026-12-25T11:42:38Z |
| draftkings|399206004|0QA399206004#2412459447_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2156 | 0.1111 | 0.1045 | False | 2026-12-22T11:52:36Z |
| draftkings|399337041|0QA399337041#2413203192_13L88808Q1-908966819Q20 | draftkings | Antonio Williams | Anytime TD Scorer | over | 0.3023 | 0.2 | 0.1023 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414131345_13L88808Q1561250129Q20 | draftkings | Adonai Mitchell | Anytime TD Scorer | over | 0.3127 | 0.2128 | 0.0999 | False | 2026-12-24T11:48:17Z |
| draftkings|399424008|0QA399424008#2413686562_13L88808Q11213714519Q20 | draftkings | Noah Fant | Anytime TD Scorer | over | 0.2242 | 0.125 | 0.0992 | False | 2026-12-26T06:22:55Z |
| draftkings|399350896|0QA399350896#2413279723_13L88808Q1-533028316Q20 | draftkings | Kevin Coleman Jr. | Anytime TD Scorer | over | 0.252 | 0.1538 | 0.0982 | False | 2026-12-26T00:21:48Z |
| draftkings|399350896|0QA399350896#2413279814_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.2885 | 0.1905 | 0.098 | False | 2026-12-26T00:21:48Z |
| draftkings|399430037|0QA399430037#2413732371_13L88808Q1372601323Q20 | draftkings | Tommy Tremble | 2+ TDs | over | 0.135 | 0.0435 | 0.0915 | False | 2026-12-22T11:52:36Z |
| draftkings|399350896|0QA399350896#2413279852_13L88808Q1-1123329864Q20 | draftkings | Derius Davis | Anytime TD Scorer | over | 0.2227 | 0.1333 | 0.0894 | False | 2026-12-26T00:21:48Z |
| draftkings|399496200|0QA399496200#2414131633_13L88808Q11061745166Q20 | draftkings | Mason Taylor | Anytime TD Scorer | over | 0.2676 | 0.1818 | 0.0857 | False | 2026-12-24T11:48:17Z |
| draftkings|399423950|0QA399423950#2413686467_13L88808Q11659488704Q20 | draftkings | Audric Estime | 2+ TDs | over | 0.1338 | 0.0526 | 0.0812 | False | 2026-12-26T06:22:55Z |
| draftkings|399211127|0QA399211127#2412489444_13L88808Q11180641602Q20 | draftkings | Nick Muse | Anytime TD Scorer | over | 0.1153 | 0.0385 | 0.0768 | False | 2026-12-26T06:22:55Z |
| draftkings|399496200|0QA399496200#2414131685_13L88808Q1-216139177Q20 | draftkings | Kenyon Sadiq | Anytime TD Scorer | over | 0.2458 | 0.1739 | 0.0719 | False | 2026-12-24T11:48:17Z |
| draftkings|399429860|0QA399429860#2413731646_13L88808Q11098635253Q20 | draftkings | Max Hurleman | Anytime TD Scorer | over | 0.1306 | 0.0667 | 0.064 | False | 2026-12-22T11:52:36Z |
| draftkings|399423950|0QA399423950#2413686822_13L88808Q1-414028114Q20 | draftkings | Spencer Rattler | 2+ TDs | over | 0.0969 | 0.0345 | 0.0624 | False | 2026-12-26T06:22:55Z |
| draftkings|399496200|0QA399496200#2414131927_13L88808Q153924003Q20 | draftkings | Andrew Beck | Anytime TD Scorer | over | 0.1441 | 0.0833 | 0.0607 | False | 2026-12-24T11:48:17Z |
| draftkings|399429860|0QA399429860#2413732074_13L88808Q1747326893Q20 | draftkings | Jonathon Brooks | Anytime TD Scorer | over | 0.2015 | 0.1429 | 0.0586 | False | 2026-12-22T11:52:36Z |
| draftkings|399350896|0QA399350896#2413279822_13L88808Q1-1146148657Q20 | draftkings | Oronde Gadsden II | Anytime TD Scorer | over | 0.1828 | 0.125 | 0.0578 | False | 2026-12-26T00:21:48Z |
| draftkings|399337041|0QA399337041#2413203172_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.1175 | 0.0625 | 0.055 | False | 2026-12-22T11:52:36Z |
| draftkings|399206054|0QA399206054#2412469015_13L88808Q11759502867Q20 | draftkings | Quez Watkins | 2+ TDs | over | 0.0577 | 0.004 | 0.0537 | False | 2026-12-22T02:17:28Z |
| draftkings|399211334|0QA399211334#2412489898_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.097 | 0.0435 | 0.0536 | False | 2026-12-26T06:22:55Z |
| draftkings|399496749|0QA399496749#2414133450_13L88808Q1-781410997Q20 | draftkings | Eli Raridon | 2+ TDs | over | 0.0803 | 0.0278 | 0.0525 | False | 2026-12-24T11:48:17Z |
| draftkings|399350896|0QA399350896#2413279789_13L88808Q11073568579Q20 | draftkings | Charlie Kolar | Anytime TD Scorer | over | 0.1948 | 0.1429 | 0.0519 | False | 2026-12-26T00:21:48Z |
| draftkings|399211127|0QA399211127#2412489128_13L88808Q1-419764349Q20 | draftkings | Jahan Dotson | Anytime TD Scorer | over | 0.2592 | 0.2083 | 0.0508 | False | 2026-12-26T06:22:55Z |
| draftkings|399496200|0QA399496200#2414131858_13L88808Q1433051443Q20 | draftkings | Jeremy Ruckert | Anytime TD Scorer | over | 0.1054 | 0.0556 | 0.0499 | False | 2026-12-24T11:48:17Z |
| draftkings|399206054|0QA399206054#2412458955_13L88808Q1-472168960Q20 | draftkings | Seth McGowan | 2+ TDs | over | 0.0783 | 0.0323 | 0.0461 | False | 2026-12-22T02:17:28Z |
| draftkings|399206004|0QA399206004#2412459480_13L88808Q1-409986828Q20 | draftkings | Drew Sample | Anytime TD Scorer | over | 0.1402 | 0.0952 | 0.045 | False | 2026-12-22T11:52:36Z |
| draftkings|399496200|0QA399496200#2414131550_13L88808Q1938922925Q20 | draftkings | Omar Cooper Jr. | Anytime TD Scorer | over | 0.2341 | 0.1905 | 0.0436 | False | 2026-12-24T11:48:17Z |
| draftkings|399424008|0QA399424008#2413686311_13L88808Q1138922171Q20 | draftkings | Devaughn Vele | Anytime TD Scorer | over | 0.2872 | 0.2439 | 0.0433 | False | 2026-12-26T06:22:55Z |
| draftkings|399429860|0QA399429860#2413731242_13L88808Q11402568200Q20 | draftkings | Pat Freiermuth | Anytime TD Scorer | over | 0.2953 | 0.2532 | 0.0421 | False | 2026-12-22T11:52:36Z |
| draftkings|399337041|0QA399337041#2413203190_13L88808Q1468752164Q20 | draftkings | Austin Ekeler | Anytime TD Scorer | over | 0.1567 | 0.1176 | 0.0391 | False | 2026-12-25T00:27:52Z |
| draftkings|399496749|0QA399496749#2414133365_13L88808Q11740203848Q20 | draftkings | Hunter Henry | 2+ TDs | over | 0.0664 | 0.0278 | 0.0386 | False | 2026-12-24T11:48:17Z |
| draftkings|399496200|0QA399496200#2414132396_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.2028 | 0.1667 | 0.0361 | False | 2026-12-24T11:48:17Z |
| draftkings|399337041|0QA399337041#2413203199_13L88808Q1-115201972Q20 | draftkings | Van Jefferson | Anytime TD Scorer | over | 0.116 | 0.0833 | 0.0327 | False | 2026-12-22T19:31:57Z |
| draftkings|399211127|0QA399211127#2412489616_13L88808Q1-1664922884Q20 | draftkings | Baker Mayfield | Anytime TD Scorer | over | 0.1738 | 0.1429 | 0.0309 | False | 2026-12-26T06:22:55Z |
| draftkings|399496749|0QA399496749#2414132472_13L88808Q1260682907Q20 | draftkings | Adonai Mitchell | 2+ TDs | over | 0.055 | 0.0244 | 0.0306 | False | 2026-12-24T11:48:17Z |
| draftkings|399206054|0QA399206054#2412459592_13L88808Q1158576549Q20 | draftkings | Joe Burrow | 2+ TDs | over | 0.0521 | 0.0217 | 0.0303 | False | 2026-12-22T11:52:36Z |
