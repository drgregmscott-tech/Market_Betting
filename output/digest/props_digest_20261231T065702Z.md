# Props Pipeline Digest -- 2026-12-31T06:57:02Z

## Run summary
- DraftKings ingestion: 681 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 1130 rows (OK)
- Estimation: 1811 rows written (from 1811 ingested rows) -- status breakdown: {'estimated': 863, 'unsupported_market_first_scorer': 537, 'unsupported_stat_type': 309, 'no_player_match': 86, 'insufficient_history': 15, 'no_line_value': 1}
- CLV logging: 5 newly flagged, 0 newly closed, 83 still open (2548 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|recs|19349 | betmgm | Tanner Koziol | recs | over | 1.0 | 0.5347 | 0.4653 | False | 2026-12-31T06:57:16Z |
| draftkings|400383144|0QA400383144#2418605257_13L88808Q11137102484Q20 | draftkings | Chris Rodriguez Jr. | Anytime TD Scorer | over | 0.3495 | 0.1111 | 0.2384 | False | 2026-12-29T03:07:29Z |
| draftkings|400455684|0QA400455684#2418992800_13L88808Q1-286456608Q20 | draftkings | Raheim Sanders | Anytime TD Scorer | over | 0.3781 | 0.1538 | 0.2243 | False | 2026-12-30T06:57:09Z |
| draftkings|400363674|0QA400363674#2418489141_13L88808Q1202378433Q20 | draftkings | Elijah Sarratt | Anytime TD Scorer | over | 0.3198 | 0.1 | 0.2198 | False | 2026-12-28T07:04:52Z |
| draftkings|400457455|0QA400457455#2419000356_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.4461 | 0.2273 | 0.2188 | False | 2026-12-28T19:19:01Z |
| betmgm|anytd|19310 | betmgm | Elijah Sarratt | anytd | over | 0.3198 | 0.1053 | 0.2146 | False | 2026-12-29T12:53:56Z |
| draftkings|400380729|0QA400380729#2418592020_13L88808Q1-2113329809Q20 | draftkings | Justin Herbert | Anytime TD Scorer | over | 0.3674 | 0.1538 | 0.2135 | False | 2026-12-28T19:19:01Z |
| draftkings|400441356|0QA400441356#2418920011_13L88808Q1938922925Q20 | draftkings | Omar Cooper Jr. | Anytime TD Scorer | over | 0.349 | 0.1429 | 0.2062 | False | 2026-12-29T22:20:14Z |
| draftkings|400441356|0QA400441356#2418920114_13L88808Q12123082164Q20 | draftkings | Isaiah Williams | Anytime TD Scorer | over | 0.2458 | 0.0526 | 0.1932 | False | 2026-12-29T22:20:14Z |
| draftkings|400455684|0QA400455684#2418996370_13L88808Q1-1278315442Q20 | draftkings | Quez Watkins | Anytime TD Scorer | over | 0.2296 | 0.0385 | 0.1912 | False | 2026-12-30T06:57:09Z |
| draftkings|400441356|0QA400441356#2418921402_13L88808Q1877705888Q20 | draftkings | Kirk Cousins | Anytime TD Scorer | over | 0.2357 | 0.0556 | 0.1801 | False | 2026-12-29T22:20:14Z |
| draftkings|400363674|0QA400363674#2418488940_13L88808Q11714132096Q20 | draftkings | Josh Cuevas | Anytime TD Scorer | over | 0.2775 | 0.1 | 0.1775 | False | 2026-12-28T07:04:52Z |
| draftkings|400457365|0QA400457365#2419000750_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.3719 | 0.2 | 0.1719 | False | 2026-12-28T19:19:01Z |
| draftkings|400455684|0QA400455684#2418996369_13L88808Q11518098280Q20 | draftkings | Anthony Richardson | Anytime TD Scorer | over | 0.4566 | 0.303 | 0.1536 | False | 2026-12-30T06:57:09Z |
| draftkings|400363674|0QA400363674#2418488556_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2156 | 0.0625 | 0.1531 | False | 2026-12-28T07:04:52Z |
| betmgm|anytd|16653 | betmgm | Anthony Richardson | anytd | over | 0.4566 | 0.3125 | 0.1441 | False | 2026-12-31T06:57:16Z |
| draftkings|400457455|0QA400457455#2419000829_13L88808Q1491696445Q20 | draftkings | Jaxon Smith-Njigba | 2+ TDs | over | 0.3277 | 0.1905 | 0.1372 | False | 2026-12-28T19:19:01Z |
| draftkings|400383144|0QA400383144#2418605290_13L88808Q1-908966819Q20 | draftkings | Antonio Williams | Anytime TD Scorer | over | 0.3897 | 0.2564 | 0.1333 | False | 2026-12-28T19:19:01Z |
| draftkings|400457365|0QA400457365#2419000322_13L88808Q1-813345382Q20 | draftkings | Tommy Tremble | Anytime TD Scorer | over | 0.4084 | 0.2778 | 0.1307 | False | 2026-12-28T19:19:01Z |
| betmgm|anytd|10126 | betmgm | Ameer Abdullah | anytd | over | 0.1922 | 0.0625 | 0.1297 | False | 2026-12-29T12:53:56Z |
| draftkings|400383144|0QA400383144#2418605285_13L88808Q1352353478Q20 | draftkings | Ameer Abdullah | Anytime TD Scorer | over | 0.1922 | 0.0667 | 0.1256 | False | 2026-12-29T03:07:29Z |
| draftkings|400440067|0QA400440067#2418915809_13L88808Q1-1604380439Q20 | draftkings | Xavier Smith | Anytime TD Scorer | over | 0.2103 | 0.1 | 0.1103 | False | 2026-12-29T12:53:56Z |
| draftkings|400363674|0QA400363674#2418488269_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.2641 | 0.1538 | 0.1103 | False | 2026-12-28T07:04:52Z |
| draftkings|400455684|0QA400455684#2418993174_13L88808Q1-348566577Q20 | draftkings | Seth McGowan | Anytime TD Scorer | over | 0.2885 | 0.1818 | 0.1067 | False | 2026-12-30T06:57:09Z |
| draftkings|400441356|0QA400441356#2418919938_13L88808Q11061745166Q20 | draftkings | Mason Taylor | Anytime TD Scorer | over | 0.2212 | 0.1176 | 0.1036 | False | 2026-12-29T22:20:14Z |
| draftkings|400441356|0QA400441356#2418919796_13L88808Q1561250129Q20 | draftkings | Adonai Mitchell | Anytime TD Scorer | over | 0.2565 | 0.1538 | 0.1026 | False | 2026-12-29T22:20:14Z |
| draftkings|400457365|0QA400457365#2419000371_13L88808Q1259912862Q20 | draftkings | John Metchie III | Anytime TD Scorer | over | 0.1828 | 0.0833 | 0.0995 | False | 2026-12-28T19:19:01Z |
| draftkings|400441356|0QA400441356#2418919667_13L88808Q1322761913Q20 | draftkings | Garrett Wilson | Anytime TD Scorer | over | 0.3803 | 0.2899 | 0.0905 | False | 2026-12-28T19:19:01Z |
| draftkings|400444671|0QA400444671#2418940833_13L88808Q1-533028316Q20 | draftkings | Kevin Coleman Jr. | Anytime TD Scorer | over | 0.2072 | 0.1176 | 0.0895 | False | 2026-12-30T06:57:09Z |
| draftkings|400380729|0QA400380729#2418592050_13L88808Q1-1123329864Q20 | draftkings | Derius Davis | Anytime TD Scorer | over | 0.1783 | 0.0909 | 0.0874 | False | 2026-12-28T19:19:01Z |
| draftkings|400440067|0QA400440067#2418915575_13L88808Q1-1484923211Q20 | draftkings | Jalen McMillan | Anytime TD Scorer | over | 0.2296 | 0.1429 | 0.0868 | False | 2026-12-29T12:53:56Z |
| draftkings|400383144|0QA400383144#2418605297_13L88808Q1711352811Q20 | draftkings | John Bates | Anytime TD Scorer | over | 0.1605 | 0.0769 | 0.0836 | False | 2026-12-29T03:07:29Z |
| draftkings|400380729|0QA400380729#2418592046_13L88808Q1-1146148657Q20 | draftkings | Oronde Gadsden II | Anytime TD Scorer | over | 0.1575 | 0.0769 | 0.0806 | False | 2026-12-28T19:19:01Z |
| draftkings|400455753|0QA400455753#2418996330_13L88808Q1-645234182Q20 | draftkings | Anthony Richardson | 2+ TDs | over | 0.1252 | 0.0476 | 0.0776 | False | 2026-12-30T06:57:09Z |
| draftkings|400363674|0QA400363674#2418488025_13L88808Q1-1846552455Q20 | draftkings | Mike Gesicki | Anytime TD Scorer | over | 0.3462 | 0.2703 | 0.076 | False | 2026-12-28T07:04:52Z |
| draftkings|400383144|0QA400383144#2418605282_13L88808Q1-1192653454Q20 | draftkings | Trevor Lawrence | Anytime TD Scorer | over | 0.2066 | 0.1333 | 0.0733 | False | 2026-12-29T03:07:29Z |
| draftkings|400441356|0QA400441356#2418920305_13L88808Q1433051443Q20 | draftkings | Jeremy Ruckert | Anytime TD Scorer | over | 0.1054 | 0.0323 | 0.0732 | False | 2026-12-29T22:20:14Z |
| draftkings|400444671|0QA400444671#2418940893_13L88808Q1-782741055Q20 | draftkings | Kyle McCord | Anytime TD Scorer | over | 0.1306 | 0.0588 | 0.0718 | False | 2026-12-30T06:57:09Z |
| draftkings|400380729|0QA400380729#2418592066_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.2134 | 0.1429 | 0.0705 | False | 2026-12-28T19:19:01Z |
| draftkings|400441356|0QA400441356#2418919831_13L88808Q1-216139177Q20 | draftkings | Kenyon Sadiq | Anytime TD Scorer | over | 0.2015 | 0.1333 | 0.0682 | False | 2026-12-29T22:20:14Z |
| draftkings|400380729|0QA400380729#2418591999_13L88808Q1-1799172597Q20 | draftkings | Quentin Johnston | Anytime TD Scorer | over | 0.3176 | 0.25 | 0.0676 | False | 2026-12-28T19:19:01Z |
| draftkings|400455753|0QA400455753#2418993615_13L88808Q1421377855Q20 | draftkings | Raheim Sanders | 2+ TDs | over | 0.0827 | 0.0164 | 0.0663 | False | 2026-12-30T06:57:09Z |
| draftkings|400457365|0QA400457365#2419000124_13L88808Q1-719490824Q20 | draftkings | Tetairoa McMillan | Anytime TD Scorer | over | 0.4917 | 0.4255 | 0.0662 | False | 2026-12-28T19:19:01Z |
| draftkings|400441356|0QA400441356#2418920396_13L88808Q153924003Q20 | draftkings | Andrew Beck | Anytime TD Scorer | over | 0.1042 | 0.0385 | 0.0657 | False | 2026-12-29T22:20:14Z |
| draftkings|400444671|0QA400444671#2418941147_13L88808Q12079458734Q20 | draftkings | Khalil Shakir | Anytime TD Scorer | over | 0.4656 | 0.4 | 0.0656 | False | 2026-12-30T06:57:09Z |
| draftkings|400381410|0QA400381410#2418594115_13L88808Q1-345614691Q20 | draftkings | Justin Herbert | 2+ TDs | over | 0.0777 | 0.0152 | 0.0626 | False | 2026-12-28T19:19:01Z |
| draftkings|400441356|0QA400441356#2418921333_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.109 | 0.0476 | 0.0614 | False | 2026-12-29T22:20:14Z |
| draftkings|400383186|0QA400383186#2418604994_13L88808Q1-1327690156Q20 | draftkings | Chris Rodriguez Jr. | 2+ TDs | over | 0.0698 | 0.011 | 0.0588 | False | 2026-12-29T03:07:29Z |
| draftkings|400381410|0QA400381410#2418594849_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.3482 | 0.2899 | 0.0583 | False | 2026-12-28T19:19:01Z |
| draftkings|400444671|0QA400444671#2418940771_13L88808Q1-1729052018Q20 | draftkings | Jaylen Wright | Anytime TD Scorer | over | 0.1293 | 0.0714 | 0.0579 | False | 2026-12-30T06:57:09Z |
| draftkings|400441148|0QA400441148#2418919275_13L88808Q11556693862Q20 | draftkings | Omar Cooper Jr. | 2+ TDs | over | 0.0696 | 0.0123 | 0.0572 | False | 2026-12-29T22:20:14Z |
| betmgm|anytd|18533 | betmgm | Kaytron Allen | anytd | over | 0.1948 | 0.1379 | 0.0569 | False | 2026-12-31T06:57:16Z |
| draftkings|400457455|0QA400457455#2419000380_13L88808Q11934492119Q20 | draftkings | Tetairoa McMillan | 2+ TDs | over | 0.1477 | 0.0909 | 0.0568 | False | 2026-12-28T19:19:01Z |
| draftkings|400444671|0QA400444671#2420729594_13L88808Q1-63262818Q20 | draftkings | Tyrell Shavers | Anytime TD Scorer | over | 0.1675 | 0.1111 | 0.0564 | False | 2026-12-30T06:57:09Z |
| draftkings|400455753|0QA400455753#2418993640_13L88808Q1282689831Q20 | draftkings | Jonathan Taylor | 2+ TDs | over | 0.1894 | 0.1333 | 0.0561 | False | 2026-12-30T06:57:09Z |
| draftkings|400457455|0QA400457455#2419000965_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.0798 | 0.0244 | 0.0554 | False | 2026-12-28T19:19:01Z |
| draftkings|400457455|0QA400457455#2419000511_13L88808Q1372601323Q20 | draftkings | Tommy Tremble | 2+ TDs | over | 0.0979 | 0.0435 | 0.0544 | False | 2026-12-28T19:19:01Z |
| draftkings|400444671|0QA400444671#2418940808_13L88808Q12045592832Q20 | draftkings | Kaytron Allen | Anytime TD Scorer | over | 0.1948 | 0.1429 | 0.0519 | False | 2026-12-30T06:57:09Z |
| draftkings|400363560|0QA400363560#2418489576_13L88808Q1-1500504756Q20 | draftkings | Elijah Sarratt | 2+ TDs | over | 0.0577 | 0.0062 | 0.0515 | False | 2026-12-28T07:04:52Z |
| draftkings|400457365|0QA400457365#2419000235_13L88808Q1747326893Q20 | draftkings | Jonathon Brooks | Anytime TD Scorer | over | 0.1675 | 0.1176 | 0.0499 | False | 2026-12-28T19:19:01Z |
| draftkings|400440067|0QA400440067#2418915819_13L88808Q1-1777326053Q20 | draftkings | Max Klare | Anytime TD Scorer | over | 0.1732 | 0.125 | 0.0482 | False | 2026-12-29T12:53:56Z |
| draftkings|400444671|0QA400444671#2418944782_13L88808Q11235745545Q20 | draftkings | Keleki Latu | Anytime TD Scorer | over | 0.0819 | 0.0345 | 0.0474 | False | 2026-12-30T06:57:09Z |
| draftkings|400444570|0QA400444570#2418940271_13L88808Q1-1360222472Q20 | draftkings | Khalil Shakir | 2+ TDs | over | 0.1308 | 0.0833 | 0.0474 | False | 2026-12-30T06:57:09Z |
| draftkings|400441148|0QA400441148#2418919137_13L88808Q180415155Q20 | draftkings | Garrett Wilson | 2+ TDs | over | 0.0838 | 0.0385 | 0.0453 | False | 2026-12-29T22:20:14Z |
| draftkings|400383186|0QA400383186#2418605198_13L88808Q18505281Q20 | draftkings | Antonio Williams | 2+ TDs | over | 0.0883 | 0.0435 | 0.0449 | False | 2026-12-29T03:07:29Z |
| draftkings|400440067|0QA400440067#2418915429_13L88808Q1621783265Q20 | draftkings | Emeka Egbuka | Anytime TD Scorer | over | 0.3346 | 0.2899 | 0.0447 | False | 2026-12-29T12:53:56Z |
| draftkings|400457365|0QA400457365#2419000188_13L88808Q1-537154100Q20 | draftkings | Jalen Coker | Anytime TD Scorer | over | 0.3254 | 0.2817 | 0.0437 | False | 2026-12-28T19:19:01Z |
| draftkings|400440067|0QA400440067#2418915525_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.3152 | 0.274 | 0.0412 | False | 2026-12-29T12:53:56Z |
| draftkings|400363560|0QA400363560#2418489341_13L88808Q1-1865349726Q20 | draftkings | Tee Higgins | 2+ TDs | over | 0.1579 | 0.1176 | 0.0403 | False | 2026-12-28T07:04:52Z |
| draftkings|400441356|0QA400441356#2418919544_13L88808Q1-1853948704Q20 | draftkings | Braelon Allen | Anytime TD Scorer | over | 0.3729 | 0.3333 | 0.0396 | False | 2026-12-29T22:20:14Z |
| draftkings|400440067|0QA400440067#2418915490_13L88808Q1-1664922884Q20 | draftkings | Baker Mayfield | Anytime TD Scorer | over | 0.1335 | 0.0952 | 0.0383 | False | 2026-12-29T12:53:56Z |
| draftkings|400383144|0QA400383144#2418605291_13L88808Q1824590443Q20 | draftkings | Jacory Croskey-Merritt | Anytime TD Scorer | over | 0.4691 | 0.4348 | 0.0343 | False | 2026-12-31T06:57:16Z |
| draftkings|400363560|0QA400363560#2418489546_13L88808Q1-966863650Q20 | draftkings | Josh Cuevas | 2+ TDs | over | 0.0427 | 0.009 | 0.0336 | False | 2026-12-28T07:04:52Z |
| draftkings|400363560|0QA400363560#2418489498_13L88808Q11746484724Q20 | draftkings | Derrick Henry | 2+ TDs | over | 0.1669 | 0.1333 | 0.0336 | False | 2026-12-28T07:04:52Z |
| draftkings|400455753|0QA400455753#2418993672_13L88808Q1-472168960Q20 | draftkings | Seth McGowan | 2+ TDs | over | 0.0463 | 0.0132 | 0.0332 | False | 2026-12-31T06:57:16Z |
| draftkings|400455684|0QA400455684#2418992744_13L88808Q1526503198Q20 | draftkings | Jerry Jeudy | Anytime TD Scorer | over | 0.1575 | 0.125 | 0.0325 | False | 2026-12-30T06:57:09Z |
| draftkings|400383144|0QA400383144#2418605298_13L88808Q11678347508Q20 | draftkings | Ben Sinnott | Anytime TD Scorer | over | 0.1232 | 0.0909 | 0.0322 | False | 2026-12-29T22:20:14Z |
| draftkings|400383186|0QA400383186#2418604883_13L88808Q1163343434Q20 | draftkings | Bhayshul Tuten | 2+ TDs | over | 0.214 | 0.1818 | 0.0322 | False | 2026-12-29T22:20:14Z |
| draftkings|400439680|0QA400439680#2418913892_13L88808Q11465714566Q20 | draftkings | Emeka Egbuka | 2+ TDs | over | 0.0635 | 0.0323 | 0.0313 | False | 2026-12-29T22:20:14Z |
| draftkings|400363674|0QA400363674#2418488662_13L88808Q1-660534674Q20 | draftkings | Derrick Henry | Anytime TD Scorer | over | 0.5189 | 0.4878 | 0.0311 | False | 2026-12-29T03:07:29Z |
| draftkings|400363674|0QA400363674#2418487950_13L88808Q11111630045Q20 | draftkings | Samaje Perine | Anytime TD Scorer | over | 0.4566 | 0.4255 | 0.0311 | False | 2026-12-28T19:19:01Z |
| draftkings|400363674|0QA400363674#2418487849_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5065 | 0.4762 | 0.0303 | False | 2026-12-28T07:04:52Z |
| draftkings|400455684|0QA400455684#2418993080_13L88808Q1-297522584Q20 | draftkings | Tyler Warren | Anytime TD Scorer | over | 0.2802 | 0.25 | 0.0302 | False | 2026-12-30T06:57:09Z |
