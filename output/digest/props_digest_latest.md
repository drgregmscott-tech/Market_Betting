# Props Pipeline Digest -- 2026-12-06T22:52:39Z

## Run summary
- DraftKings ingestion: 171 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 298 rows (OK)
- Estimation: 469 rows written (from 469 ingested rows) -- status breakdown: {'estimated': 227, 'unsupported_stat_type': 119, 'unsupported_market_first_scorer': 93, 'no_player_match': 27, 'insufficient_history': 3}
- CLV logging: 29 newly flagged, 0 newly closed, 31 still open (2016 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|393906579|0QA393906579#2389131531_13L88808Q11098635253Q20 | draftkings | Max Hurleman | Anytime TD Scorer | over | 0.3677 | 0.0435 | 0.3242 | False | 2026-12-06T22:52:53Z |
| betmgm|anytd|19120 | betmgm | Max Hurleman | anytd | over | 0.3677 | 0.0606 | 0.3071 | False | 2026-12-01T22:55:22Z |
| draftkings|393906579|0QA393906579#2387502490_13L88808Q1-1461677560Q20 | draftkings | Foster Moreau | Anytime TD Scorer | over | 0.3961 | 0.0952 | 0.3008 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2387608462_13L88808Q1795642865Q20 | draftkings | Dak Prescott | Anytime TD Scorer | over | 0.3719 | 0.125 | 0.2469 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2391724593_13L88808Q11707072676Q20 | draftkings | Emanuel Wilson | Anytime TD Scorer | over | 0.4937 | 0.25 | 0.2437 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2388785242_13L88808Q12056061885Q20 | draftkings | Javonte Williams | 2+ TDs | over | 0.4287 | 0.1905 | 0.2382 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502489_13L88808Q12058064406Q20 | draftkings | Marvin Harrison Jr. | Anytime TD Scorer | over | 0.395 | 0.1667 | 0.2283 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502493_13L88808Q1-1683593135Q20 | draftkings | Marlin Klein | Anytime TD Scorer | over | 0.276 | 0.0588 | 0.2171 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502478_13L88808Q11402568200Q20 | draftkings | Pat Freiermuth | Anytime TD Scorer | over | 0.3513 | 0.1538 | 0.1974 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502486_13L88808Q12038958166Q20 | draftkings | Dalton Schultz | Anytime TD Scorer | over | 0.3064 | 0.1333 | 0.1731 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2387608458_13L88808Q1-1127265655Q20 | draftkings | George Pickens | Anytime TD Scorer | over | 0.5218 | 0.3704 | 0.1514 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502473_13L88808Q11791428316Q20 | draftkings | DK Metcalf | Anytime TD Scorer | over | 0.3373 | 0.2 | 0.1373 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2387608449_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.4183 | 0.2857 | 0.1326 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502477_13L88808Q11665380004Q20 | draftkings | Roman Wilson | Anytime TD Scorer | over | 0.2156 | 0.0833 | 0.1323 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502484_13L88808Q11759839095Q20 | draftkings | Nico Collins | Anytime TD Scorer | over | 0.4612 | 0.3333 | 0.1278 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502488_13L88808Q1-1444150535Q20 | draftkings | Xavier Hutchinson | Anytime TD Scorer | over | 0.2856 | 0.1739 | 0.1117 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2391724592_13L88808Q1-1357951342Q20 | draftkings | Emanuel Wilson | 2+ TDs | over | 0.1491 | 0.0385 | 0.1107 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2388785244_13L88808Q11452024780Q20 | draftkings | George Pickens | 2+ TDs | over | 0.169 | 0.0714 | 0.0976 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134590_13L88808Q1257323792Q20 | draftkings | Foster Moreau | 2+ TDs | over | 0.0915 | 0.0099 | 0.0816 | False | 2026-12-06T22:52:53Z |
| draftkings|393906579|0QA393906579#2387502476_13L88808Q1-1532462247Q20 | draftkings | Darnell Washington | Anytime TD Scorer | over | 0.2212 | 0.1429 | 0.0783 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134588_13L88808Q1-1332651400Q20 | draftkings | Marvin Harrison Jr. | 2+ TDs | over | 0.091 | 0.0164 | 0.0746 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134580_13L88808Q1486358894Q20 | draftkings | Max Hurleman | 2+ TDs | over | 0.0778 | 0.005 | 0.0729 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134583_13L88808Q1-721675132Q20 | draftkings | Nico Collins | 2+ TDs | over | 0.128 | 0.0556 | 0.0724 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2387608459_13L88808Q1-24141105Q20 | draftkings | Ryan Flournoy | Anytime TD Scorer | over | 0.2748 | 0.2041 | 0.0708 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2388785246_13L88808Q11269559575Q20 | draftkings | Dak Prescott | 2+ TDs | over | 0.0798 | 0.0123 | 0.0674 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2388785239_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.1031 | 0.0435 | 0.0597 | False | 2026-12-06T22:52:53Z |
| betmgm|anytd|17830 | betmgm | Joe Milton | anytd | over | 0.3198 | 0.2632 | 0.0567 | False | 2026-12-04T13:58:32Z |
| draftkings|394236018|0QA394236018#2389134574_13L88808Q1-162258478Q20 | draftkings | Pat Freiermuth | 2+ TDs | over | 0.0705 | 0.0152 | 0.0554 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134572_13L88808Q1-2121935466Q20 | draftkings | DK Metcalf | 2+ TDs | over | 0.0646 | 0.0196 | 0.045 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134586_13L88808Q11595670410Q20 | draftkings | Dalton Schultz | 2+ TDs | over | 0.0527 | 0.0123 | 0.0403 | False | 2026-12-06T22:52:53Z |
| draftkings|394236018|0QA394236018#2389134591_13L88808Q11568418663Q20 | draftkings | Marlin Klein | 2+ TDs | over | 0.0422 | 0.005 | 0.0372 | False | 2026-12-06T22:52:53Z |
