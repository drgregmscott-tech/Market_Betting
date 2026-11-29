# Props Pipeline Digest -- 2026-11-29T22:47:35Z

## Run summary
- DraftKings ingestion: 179 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 256 rows (OK)
- Estimation: 435 rows written (from 435 ingested rows) -- status breakdown: {'estimated': 217, 'unsupported_market_first_scorer': 98, 'unsupported_stat_type': 90, 'no_player_match': 23, 'insufficient_history': 7}
- CLV logging: 18 newly flagged, 0 newly closed, 20 still open (1874 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|391978522|0QA391978522#2378228426_13L88808Q1925853180Q20 | draftkings | Ian Thomas | Anytime TD Scorer | over | 0.3173 | 0.0625 | 0.2548 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378926_13L88808Q11141276074Q20 | draftkings | Sean Tucker | Anytime TD Scorer | over | 0.2882 | 0.0588 | 0.2294 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378933_13L88808Q1850190615Q20 | draftkings | Chuba Hubbard | Anytime TD Scorer | over | 0.7018 | 0.5 | 0.2018 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840817_13L88808Q1-2084365438Q20 | draftkings | Chuba Hubbard | 2+ TDs | over | 0.341 | 0.1429 | 0.1981 | False | 2026-11-29T22:47:48Z |
| draftkings|391978522|0QA391978522#2378228423_13L88808Q1-803711707Q20 | draftkings | Jack Bech | Anytime TD Scorer | over | 0.3397 | 0.1667 | 0.173 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378927_13L88808Q12127282699Q20 | draftkings | Ted Hurst | Anytime TD Scorer | over | 0.4035 | 0.2326 | 0.1709 | False | 2026-11-29T22:47:48Z |
| betmgm|anytd|18886 | betmgm | Lan Larison | anytd | over | 0.2704 | 0.1 | 0.1704 | False | 2026-11-28T00:10:07Z |
| draftkings|391978522|0QA391978522#2378228424_13L88808Q1-1734795254Q20 | draftkings | Fernando Mendoza | Anytime TD Scorer | over | 0.276 | 0.1429 | 0.1331 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840805_13L88808Q1-416383636Q20 | draftkings | Bucky Irving | 2+ TDs | over | 0.2991 | 0.1739 | 0.1252 | False | 2026-11-29T22:47:48Z |
| draftkings|391978522|0QA391978522#2378228410_13L88808Q1184390672Q20 | draftkings | Deshaun Watson | Anytime TD Scorer | over | 0.3203 | 0.2128 | 0.1075 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378941_13L88808Q1-619052431Q20 | draftkings | Mitchell Evans | Anytime TD Scorer | over | 0.2015 | 0.1111 | 0.0904 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2380113125_13L88808Q11890020597Q20 | draftkings | Anthony Tyus III | Anytime TD Scorer | over | 0.1054 | 0.0196 | 0.0858 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840809_13L88808Q1358445554Q20 | draftkings | Ted Hurst | 2+ TDs | over | 0.0953 | 0.0323 | 0.063 | False | 2026-11-29T22:47:48Z |
| draftkings|392011210|0QA392011210#2378378936_13L88808Q1294436062Q20 | draftkings | Darren Waller | Anytime TD Scorer | over | 0.2882 | 0.2273 | 0.061 | False | 2026-11-29T22:47:48Z |
| betmgm|anytd|15559 | betmgm | Simi Fehoko | anytd | over | 0.2059 | 0.1481 | 0.0578 | False | 2026-11-28T08:09:38Z |
| draftkings|392711041|0QA392711041#2381685678_13L88808Q11767271609Q20 | draftkings | Ian Thomas | 2+ TDs | over | 0.0567 | 0.0058 | 0.0509 | False | 2026-11-29T22:47:48Z |
| draftkings|392711041|0QA392711041#2381685672_13L88808Q1-488560338Q20 | draftkings | Jack Bech | 2+ TDs | over | 0.0656 | 0.0152 | 0.0505 | False | 2026-11-29T22:47:48Z |
| draftkings|392328609|0QA392328609#2379840813_13L88808Q1-1540780736Q20 | draftkings | Sean Tucker | 2+ TDs | over | 0.0462 | 0.0066 | 0.0396 | False | 2026-11-29T22:47:48Z |
| draftkings|392711041|0QA392711041#2381685659_13L88808Q1-1099723641Q20 | draftkings | Deshaun Watson | 2+ TDs | over | 0.0579 | 0.0244 | 0.0335 | False | 2026-11-29T22:47:48Z |
| draftkings|391978522|0QA391978522#2378228419_13L88808Q12025358379Q20 | draftkings | Tre Tucker | Anytime TD Scorer | over | 0.1989 | 0.1667 | 0.0323 | False | 2026-11-29T22:47:48Z |
