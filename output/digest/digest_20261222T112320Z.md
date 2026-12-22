# Pipeline Digest -- 2026-12-22T11:23:20Z

## Run summary
- Ingestion: 25819 rows (PrizePicks OK, Underdog OK)
- Estimation: 25819 rows estimated (from 25819 ingested props)
- CLV logging: 26 newly flagged, 0 newly closed, 26 still open (112891 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18388161 | prizepicks | Fernando Mendoza | Pass Yards | under | 0.35094246505677495 | 2026-12-22T11:27:52Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18388157 | prizepicks | Justin Herbert | Pass Yards | under | 0.35094246505677495 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388152 | prizepicks | Anthony Richardson Sr. | Pass Yards | under | 0.3271713161221329 | 2026-12-22T11:27:52Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18388158 | prizepicks | Malik Willis | Pass Yards | under | 0.3225663688794176 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388162 | prizepicks | Brock Purdy | Pass Yards | under | 0.279688769629871 | 2026-12-22T11:27:52Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18388164 | prizepicks | Dak Prescott | Pass Yards | under | 0.24545513418421694 | 2026-12-22T11:27:52Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18388166 | prizepicks | Jared Goff | Pass Yards | under | 0.2154696385647451 | 2026-12-22T11:27:52Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18388151 | prizepicks | Joe Burrow | Pass Yards | under | 0.2060236962738098 | 2026-12-22T11:27:52Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18388156 | prizepicks | Geno Smith | Pass Yards | under | 0.19900656764255154 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388154 | prizepicks | Kirk Cousins | Pass Yards | under | 0.19609399077275502 | 2026-12-22T11:27:52Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18388409 | prizepicks | Sean Tucker | Rush Yards | under | 0.1955763715090405 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388550 | prizepicks | Ladd McConkey | Rec Yards | under | 0.1350897236254316 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388554 | prizepicks | Trey McBride | Rec Yards | under | 0.1164467614395257 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388412 | prizepicks | Omarion Hampton | Rush Yards | under | 0.10452289949166182 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388541 | prizepicks | Tyler Warren | Rec Yards | under | 0.081206307376262 | 2026-12-22T11:27:52Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18388557 | prizepicks | Brock Bowers | Rec Yards | under | 0.07353372675819592 | 2026-12-22T11:27:52Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18386406 | prizepicks | Alex Taylor | Recs | under | 0.056013269474556315 | 2026-12-22T11:27:52Z | 2026-12-22T17:00:00.000-05:00 |
| prizepicks|18388417 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.051343740786006786 | 2026-12-22T11:27:52Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18388563 | prizepicks | Malik Nabers | Rec Yards | under | 0.049241866154354885 | 2026-12-22T11:27:52Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18331243 | prizepicks | Nick Minicucci | Pass Comp | under | 0.04801881986851886 | 2026-12-22T11:27:52Z | 2026-12-22T13:30:00.000-05:00 |
| prizepicks|18388555 | prizepicks | Harrison Wallace III | Rec Yards | under | 0.04398091483112232 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18407588 | prizepicks | Kam Davis | Rush Atts | under | 0.04348406616120115 | 2026-12-22T11:27:52Z | 2026-12-23T21:00:00.000-05:00 |
| prizepicks|18388415 | prizepicks | Tony Pollard | Rush Yards | under | 0.0425921841008704 | 2026-12-22T11:27:52Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18388539 | prizepicks | Ja'Marr Chase | Rec Yards | under | 0.04044024795137757 | 2026-12-22T11:27:52Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18388564 | prizepicks | Isaiah Likely | Rec Yards | under | 0.03549707179291328 | 2026-12-22T11:27:52Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18388545 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.03263343286904119 | 2026-12-22T11:27:52Z | 2026-12-26T20:00:00.000-05:00 |
