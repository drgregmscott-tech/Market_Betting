# Props Pipeline Digest -- 2026-12-20T23:46:35Z

## Run summary
- DraftKings ingestion: 168 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 237 rows (OK)
- Estimation: 405 rows written (from 405 ingested rows) -- status breakdown: {'estimated': 199, 'unsupported_market_first_scorer': 91, 'unsupported_stat_type': 87, 'no_player_match': 24, 'insufficient_history': 3, 'no_line_value': 1}
- CLV logging: 29 newly flagged, 0 newly closed, 30 still open (2311 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| betmgm|anytd|19445 | betmgm | Reggie Virgil | anytd | over | 0.4676 | 0.16 | 0.3076 | False | 2026-12-16T21:19:34Z |
| draftkings|397722652|0QA397722652#2405081652_13L88808Q11455054237Q20 | draftkings | Jahmyr Gibbs | 2+ TDs | over | 0.5073 | 0.2532 | 0.2541 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405078151_13L88808Q1480222870Q20 | draftkings | Jameson Williams | Anytime TD Scorer | over | 0.5121 | 0.274 | 0.2382 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436105_13L88808Q1641834418Q20 | draftkings | Emmett Johnson | Anytime TD Scorer | over | 0.3755 | 0.1667 | 0.2088 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436606_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.3075 | 0.1333 | 0.1742 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436559_13L88808Q1-1828996474Q20 | draftkings | Rhamondre Stevenson | Anytime TD Scorer | over | 0.5265 | 0.3636 | 0.1629 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405078190_13L88808Q1-1939996255Q20 | draftkings | Jared Goff | Anytime TD Scorer | over | 0.2227 | 0.0625 | 0.1602 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436946_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.2676 | 0.1176 | 0.1499 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436904_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.1813 | 0.0385 | 0.1428 | False | 2026-12-20T23:46:48Z |
| draftkings|397722652|0QA397722652#2405078131_13L88808Q1-106544391Q20 | draftkings | Jameson Williams | 2+ TDs | over | 0.162 | 0.0435 | 0.1185 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404435803_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.4089 | 0.2985 | 0.1104 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436231_13L88808Q1-1195662886Q20 | draftkings | Cyrus Allen | Anytime TD Scorer | over | 0.2635 | 0.1538 | 0.1097 | False | 2026-12-20T23:46:48Z |
| draftkings|397615223|0QA397615223#2404436806_13L88808Q1-1063669179Q20 | draftkings | Rhamondre Stevenson | 2+ TDs | over | 0.1725 | 0.0667 | 0.1059 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405078170_13L88808Q11283746776Q20 | draftkings | Isaac TeSlaa | Anytime TD Scorer | over | 0.2199 | 0.1176 | 0.1023 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405077805_13L88808Q1-1925670364Q20 | draftkings | Jordan Mason | Anytime TD Scorer | over | 0.4632 | 0.3704 | 0.0929 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436763_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.2137 | 0.125 | 0.0887 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436661_13L88808Q1950577073Q20 | draftkings | Mack Hollins | Anytime TD Scorer | over | 0.2221 | 0.1429 | 0.0792 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404506666_13L88808Q11958986630Q20 | draftkings | Kyle Williams | Anytime TD Scorer | over | 0.116 | 0.0435 | 0.0726 | False | 2026-12-20T23:46:48Z |
| draftkings|397615223|0QA397615223#2404436590_13L88808Q11061329834Q20 | draftkings | Emmett Johnson | 2+ TDs | over | 0.0815 | 0.0196 | 0.0619 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405079885_13L88808Q1313197721Q20 | draftkings | Myles Price | Anytime TD Scorer | over | 0.1354 | 0.0769 | 0.0584 | False | 2026-12-20T23:46:48Z |
| draftkings|397615223|0QA397615223#2404436247_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.2734 | 0.2174 | 0.056 | False | 2026-12-20T23:46:48Z |
| draftkings|397722652|0QA397722652#2405077815_13L88808Q12035102454Q20 | draftkings | Jordan Mason | 2+ TDs | over | 0.1293 | 0.0769 | 0.0523 | False | 2026-12-20T23:46:48Z |
| draftkings|397615223|0QA397615223#2404436332_13L88808Q1321951862Q20 | draftkings | Travis Kelce | 2+ TDs | over | 0.0981 | 0.0476 | 0.0505 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436447_13L88808Q1-985183007Q20 | draftkings | Andrew Armstrong | Anytime TD Scorer | over | 0.0911 | 0.0435 | 0.0477 | False | 2026-12-20T23:46:48Z |
| draftkings|397722809|0QA397722809#2405078012_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.1275 | 0.0833 | 0.0441 | False | 2026-12-20T23:46:48Z |
| draftkings|397615223|0QA397615223#2404436891_13L88808Q1652552487Q20 | draftkings | Romeo Doubs | 2+ TDs | over | 0.0531 | 0.0132 | 0.0399 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404437020_13L88808Q1-1380862881Q20 | draftkings | Lan Larison | Anytime TD Scorer | over | 0.1232 | 0.0833 | 0.0398 | False | 2026-12-20T23:46:48Z |
| betmgm|anytd|17908 | betmgm | Brevyn Spann-Ford | anytd | over | 0.1293 | 0.0909 | 0.0384 | False | 2026-12-20T23:46:48Z |
| draftkings|397614271|0QA397614271#2404436707_13L88808Q1-205213128Q20 | draftkings | Demario Douglas | Anytime TD Scorer | over | 0.1426 | 0.1111 | 0.0315 | False | 2026-12-20T23:46:48Z |
| draftkings|397722652|0QA397722652#2405078084_13L88808Q176672589Q20 | draftkings | Amon-Ra St. Brown | 2+ TDs | over | 0.1424 | 0.1111 | 0.0313 | False | 2026-12-20T23:46:48Z |
