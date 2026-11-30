# Props Pipeline Digest -- 2026-11-30T08:47:09Z

## Run summary
- DraftKings ingestion: 168 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 91 rows (OK)
- Estimation: 259 rows written (from 259 ingested rows) -- status breakdown: {'estimated': 134, 'unsupported_market_first_scorer': 73, 'unsupported_stat_type': 31, 'no_player_match': 17, 'insufficient_history': 4}
- CLV logging: 7 newly flagged, 0 newly closed, 17 still open (1881 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|393936333|0QA393936333#2387671989_13L88808Q1917552914Q20 | draftkings | Kenneth Walker III | 2+ TDs | over | 0.4125 | 0.1538 | 0.2586 | False | 2026-11-30T08:47:21Z |
| draftkings|392011210|0QA392011210#2378378926_13L88808Q11141276074Q20 | draftkings | Sean Tucker | Anytime TD Scorer | over | 0.2882 | 0.0588 | 0.2294 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378933_13L88808Q1850190615Q20 | draftkings | Chuba Hubbard | Anytime TD Scorer | over | 0.7018 | 0.5 | 0.2018 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840817_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.341 | 0.1429 | 0.1981 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378927_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.4035 | 0.2326 | 0.1709 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840805_13L88808Q1-416383636Q20 | draftkings | Bucky Irving | 2+ TDs | over | 0.2991 | 0.1739 | 0.1252 | False | 2026-11-29T22:47:48Z |
| draftkings|393900236|0QA393900236#2387462916_13L88808Q1-511040682Q20 | draftkings | Travis Kelce | Anytime TD Scorer | over | 0.4157 | 0.3175 | 0.0982 | False | 2026-11-30T08:47:21Z |
| draftkings|392011210|0QA392011210#2378378941_13L88808Q1-619052431Q20 | draftkings | Mitchell Evans | Anytime TD Scorer | over | 0.2015 | 0.1111 | 0.0904 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2380113125_13L88808Q11890020597Q20 | draftkings | Anthony Tyus III | Anytime TD Scorer | over | 0.1054 | 0.0196 | 0.0858 | False | 2026-11-29T22:47:48Z |
| draftkings|393900236|0QA393900236#2387462907_13L88808Q1-1604380439Q20 | draftkings | Xavier Smith | Anytime TD Scorer | over | 0.2015 | 0.1176 | 0.0838 | False | 2026-11-30T08:47:21Z |
| draftkings|392328609|0QA392328609#2379840809_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.0953 | 0.0323 | 0.063 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378936_13L88808Q1294436062Q20 | draftkings | Darren Waller | Anytime TD Scorer | over | 0.2882 | 0.2273 | 0.061 | False | 2026-11-29T22:47:48Z |
| draftkings|393936333|0QA393936333#2387671990_13L88808Q1321951862Q20 | draftkings | Travis Kelce | 2+ TDs | over | 0.1017 | 0.0526 | 0.0491 | False | 2026-11-30T08:47:21Z |
| draftkings|393900236|0QA393900236#2387462922_13L88808Q1-1195662886Q20 | draftkings | Cyrus Allen | Anytime TD Scorer | over | 0.1441 | 0.0952 | 0.0488 | False | 2026-11-30T08:47:21Z |
| draftkings|393936333|0QA393936333#2387671975_13L88808Q11181433178Q20 | draftkings | Blake Corum | 2+ TDs | over | 0.1978 | 0.1538 | 0.0439 | False | 2026-11-30T08:47:21Z |
| draftkings|392328609|0QA392328609#2379840813_13L88808Q1-1540780736Q20 | draftkings | Sean Tucker | 2+ TDs | over | 0.0462 | 0.0066 | 0.0396 | False | 2026-11-29T22:47:48Z |
| draftkings|393936333|0QA393936333#2387671976_13L88808Q1-166127884Q20 | draftkings | Kyren Williams | 2+ TDs | over | 0.1348 | 0.1 | 0.0348 | False | 2026-11-30T08:47:21Z |
