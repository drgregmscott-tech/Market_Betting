# Props Pipeline Digest -- 2026-12-28T07:04:40Z

## Run summary
- DraftKings ingestion: 172 rows across 8 events (OK)
- FanDuel ingestion: 0 rows (OK)
- BetMGM ingestion (via Rotowire): 72 rows (OK)
- Estimation: 244 rows written (from 244 ingested rows) -- status breakdown: {'estimated': 123, 'unsupported_market_first_scorer': 72, 'unsupported_stat_type': 24, 'no_player_match': 19, 'insufficient_history': 6}
- CLV logging: 18 newly flagged, 0 newly closed, 18 still open (2473 total ever logged)

## Currently open flags
Sizing is a manual step (`sizing_engine.py props size`, Session 6.4) -- this table is what to scan to pick a flag worth sizing. `implied_prob_includes_field_vig` matters here more than for the other tracks: a row still reporting True carries a real, separate uncertainty (Session 6.4's `PROPS_FIELD_VIG_UNRESOLVED_MULTIPLIER` dampener) that a bigger raw edge number does not describe.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_model_prob | first_flagged_market_price | first_flagged_edge | implied_prob_includes_field_vig | first_flagged_at |
|---|---|---|---|---|---|---|---|---|---|
| draftkings|399476141|0QA399476141#2414047982_13L88808Q1-98347530Q20 | draftkings | Tyrone Tracy Jr. | Anytime TD Scorer | over | 0.4606 | 0.2083 | 0.2522 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418489141_13L88808Q1202378433Q20 | draftkings | Elijah Sarratt | Anytime TD Scorer | over | 0.3198 | 0.1 | 0.2198 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418488940_13L88808Q11714132096Q20 | draftkings | Josh Cuevas | Anytime TD Scorer | over | 0.2775 | 0.1 | 0.1775 | False | 2026-12-28T07:04:52Z |
| draftkings|399476141|0QA399476141#2414047996_13L88808Q11930260006Q20 | draftkings | Devin Singletary | Anytime TD Scorer | over | 0.2105 | 0.0476 | 0.1629 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418488556_13L88808Q11974991558Q20 | draftkings | Colbie Young | Anytime TD Scorer | over | 0.2156 | 0.0625 | 0.1531 | False | 2026-12-28T07:04:52Z |
| draftkings|399475980|0QA399475980#2414048068_13L88808Q11455054237Q20 | draftkings | Jahmyr Gibbs | 2+ TDs | over | 0.532 | 0.4167 | 0.1153 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418488269_13L88808Q1219777051Q20 | draftkings | Joe Burrow | Anytime TD Scorer | over | 0.2641 | 0.1538 | 0.1103 | False | 2026-12-28T07:04:52Z |
| draftkings|399475980|0QA399475980#2414048364_13L88808Q1-264458659Q20 | draftkings | Tyrone Tracy Jr. | 2+ TDs | over | 0.1276 | 0.0244 | 0.1032 | False | 2026-12-28T07:04:52Z |
| draftkings|399476141|0QA399476141#2414047616_13L88808Q1-1939996255Q20 | draftkings | Jared Goff | Anytime TD Scorer | over | 0.1783 | 0.0952 | 0.0831 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418488025_13L88808Q1-1846552455Q20 | draftkings | Mike Gesicki | Anytime TD Scorer | over | 0.3462 | 0.2703 | 0.076 | False | 2026-12-28T07:04:52Z |
| draftkings|399476141|0QA399476141#2414048104_13L88808Q1392422173Q20 | draftkings | Xavier Gipson | Anytime TD Scorer | over | 0.1479 | 0.0769 | 0.0709 | False | 2026-12-28T07:04:52Z |
| draftkings|399476141|0QA399476141#2414048029_13L88808Q1-534343686Q20 | draftkings | Theo Johnson | Anytime TD Scorer | over | 0.1335 | 0.0714 | 0.0621 | False | 2026-12-28T07:04:52Z |
| draftkings|400363560|0QA400363560#2418489576_13L88808Q1-1500504756Q20 | draftkings | Elijah Sarratt | 2+ TDs | over | 0.0577 | 0.0062 | 0.0515 | False | 2026-12-28T07:04:52Z |
| draftkings|400363560|0QA400363560#2418489341_13L88808Q1-1865349726Q20 | draftkings | Tee Higgins | 2+ TDs | over | 0.1579 | 0.1176 | 0.0403 | False | 2026-12-28T07:04:52Z |
| draftkings|399476141|0QA399476141#2414047917_13L88808Q1-1809117535Q20 | draftkings | Isaiah Likely | Anytime TD Scorer | over | 0.421 | 0.3846 | 0.0364 | False | 2026-12-28T07:04:52Z |
| draftkings|400363560|0QA400363560#2418489498_13L88808Q11746484724Q20 | draftkings | Derrick Henry | 2+ TDs | over | 0.1669 | 0.1333 | 0.0336 | False | 2026-12-28T07:04:52Z |
| draftkings|400363560|0QA400363560#2418489546_13L88808Q1-966863650Q20 | draftkings | Josh Cuevas | 2+ TDs | over | 0.0427 | 0.009 | 0.0336 | False | 2026-12-28T07:04:52Z |
| draftkings|400363674|0QA400363674#2418487849_13L88808Q1106346443Q20 | draftkings | Tee Higgins | Anytime TD Scorer | over | 0.5065 | 0.4762 | 0.0303 | False | 2026-12-28T07:04:52Z |
