# Props Pipeline Digest -- 2026-12-07T08:40:46Z

## Run summary
- DraftKings ingestion: 161 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 82 rows (OK)
- Estimation: 243 rows written (from 243 ingested rows) -- status breakdown: {'estimated': 131, 'unsupported_market_first_scorer': 69, 'unsupported_stat_type': 27, 'no_player_match': 16}
- CLV logging: 16 newly flagged, 0 newly closed, 26 still open (2032 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|393924758|0QA393924758#2387608462_13L88808Q1795642865Q20 | draftkings | Dak Prescott | Anytime TD Scorer | over | 0.3719 | 0.125 | 0.2469 | False | 2026-12-06T22:52:53Z |
| draftkings|393924758|0QA393924758#2391724593_13L88808Q11707072676Q20 | draftkings | Emanuel Wilson | Anytime TD Scorer | over | 0.4937 | 0.25 | 0.2437 | False | 2026-12-06T22:52:53Z |
| draftkings|394177486|0QA394177486#2388785242_13L88808Q12056061885Q20 | draftkings | Javonte Williams | 2+ TDs | over | 0.4287 | 0.1905 | 0.2382 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396730324_13L88808Q1-349638135Q20 | draftkings | Romeo Doubs | Anytime TD Scorer | over | 0.3683 | 0.1667 | 0.2016 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730330_13L88808Q1-2056923875Q20 | draftkings | Efton Chism III | Anytime TD Scorer | over | 0.2103 | 0.0435 | 0.1668 | False | 2026-12-07T08:41:00Z |
| draftkings|393924758|0QA393924758#2387608458_13L88808Q1-1127265655Q20 | draftkings | George Pickens | Anytime TD Scorer | over | 0.5218 | 0.3704 | 0.1514 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396730332_13L88808Q1-1380862881Q20 | draftkings | Lan Larison | Anytime TD Scorer | over | 0.1675 | 0.0345 | 0.133 | False | 2026-12-07T08:41:00Z |
| draftkings|393924758|0QA393924758#2387608449_13L88808Q1-1216598181Q20 | draftkings | Cooper Kupp | Anytime TD Scorer | over | 0.4183 | 0.2857 | 0.1326 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396730321_13L88808Q1-1828996474Q20 | draftkings | Rhamondre Stevenson | Anytime TD Scorer | over | 0.5907 | 0.4762 | 0.1145 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730323_13L88808Q1950577073Q20 | draftkings | Mack Hollins | Anytime TD Scorer | over | 0.2666 | 0.1538 | 0.1127 | False | 2026-12-07T08:41:00Z |
| draftkings|394177486|0QA394177486#2391724592_13L88808Q1-1357951342Q20 | draftkings | Emanuel Wilson | 2+ TDs | over | 0.1491 | 0.0385 | 0.1107 | False | 2026-12-06T22:52:53Z |
| draftkings|395961976|0QA395961976#2396893517_13L88808Q1-1063669179Q20 | draftkings | Rhamondre Stevenson | 2+ TDs | over | 0.2251 | 0.1176 | 0.1074 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730345_13L88808Q1-1841072915Q20 | draftkings | Gavin Bartholomew | Anytime TD Scorer | over | 0.1675 | 0.0625 | 0.105 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730329_13L88808Q1-39347883Q20 | draftkings | Eli Raridon | Anytime TD Scorer | over | 0.2676 | 0.1667 | 0.1009 | False | 2026-12-07T08:41:00Z |
| draftkings|394177486|0QA394177486#2388785244_13L88808Q11452024780Q20 | draftkings | George Pickens | 2+ TDs | over | 0.169 | 0.0714 | 0.0976 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396730338_13L88808Q12135347711Q20 | draftkings | Aaron Jones | Anytime TD Scorer | over | 0.5084 | 0.4167 | 0.0917 | False | 2026-12-07T08:41:00Z |
| draftkings|393924758|0QA393924758#2387608459_13L88808Q1-24141105Q20 | draftkings | Ryan Flournoy | Anytime TD Scorer | over | 0.2748 | 0.2041 | 0.0708 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396730326_13L88808Q1-1762786291Q20 | draftkings | Hunter Henry | Anytime TD Scorer | over | 0.2592 | 0.1905 | 0.0687 | False | 2026-12-07T08:41:00Z |
| draftkings|395961976|0QA395961976#2396893576_13L88808Q1-1688946076Q20 | draftkings | Aaron Jones | 2+ TDs | over | 0.1593 | 0.0909 | 0.0684 | False | 2026-12-07T08:41:00Z |
| draftkings|394177486|0QA394177486#2388785246_13L88808Q11269559575Q20 | draftkings | Dak Prescott | 2+ TDs | over | 0.0798 | 0.0123 | 0.0674 | False | 2026-12-06T22:52:53Z |
| draftkings|395961976|0QA395961976#2396893523_13L88808Q1652552487Q20 | draftkings | Romeo Doubs | 2+ TDs | over | 0.0781 | 0.0164 | 0.0617 | False | 2026-12-07T08:41:00Z |
| draftkings|394177486|0QA394177486#2388785239_13L88808Q1-1758481335Q20 | draftkings | Cooper Kupp | 2+ TDs | over | 0.1031 | 0.0435 | 0.0597 | False | 2026-12-06T22:52:53Z |
| draftkings|395931190|0QA395931190#2396790789_13L88808Q1313197721Q20 | draftkings | Myles Price | Anytime TD Scorer | over | 0.1354 | 0.0833 | 0.052 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730328_13L88808Q11958986630Q20 | draftkings | Kyle Williams | Anytime TD Scorer | over | 0.116 | 0.0667 | 0.0494 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730344_13L88808Q11805711602Q20 | draftkings | Cody White | Anytime TD Scorer | over | 0.1393 | 0.0952 | 0.0441 | False | 2026-12-07T08:41:00Z |
| draftkings|395931190|0QA395931190#2396730325_13L88808Q1-205213128Q20 | draftkings | Demario Douglas | Anytime TD Scorer | over | 0.1867 | 0.1538 | 0.0329 | False | 2026-12-07T08:41:00Z |
