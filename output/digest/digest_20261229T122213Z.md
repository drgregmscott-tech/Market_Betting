# Pipeline Digest -- 2026-12-29T12:22:13Z

## Run summary
- Ingestion: 42170 rows (PrizePicks OK, Underdog OK)
- Estimation: 42170 rows estimated (from 42170 ingested props)
- CLV logging: 29 newly flagged, 0 newly closed, 31 still open (113025 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18585096 | prizepicks | Justin Jefferson | Rec Yards | under | 0.35094246505677495 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584936 | prizepicks | Fernando Mendoza | Pass Yards | under | 0.35094246505677495 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18584941 | prizepicks | Jordan Love | Pass Yards | under | 0.2871682511453072 | 2026-12-29T12:30:57Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18584939 | prizepicks | Tanner McKee | Pass Yards | under | 0.28612520167625843 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584935 | prizepicks | Dak Prescott | Pass Yards | under | 0.2829359131300557 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584938 | prizepicks | Brock Purdy | Pass Yards | under | 0.2619950034954015 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584931 | prizepicks | Shedeur Sanders | Pass Yards | under | 0.2454881810130919 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584929 | prizepicks | Josh Allen | Pass Yards | under | 0.2322257048393822 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584937 | prizepicks | Caleb Williams | Pass Yards | under | 0.21220099114784452 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584928 | prizepicks | Kirk Cousins | Pass Yards | under | 0.14500266397768447 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585105 | prizepicks | Tyler Warren | Rec Yards | under | 0.13152421520836144 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585116 | prizepicks | Brock Bowers | Rec Yards | under | 0.12912139631073805 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18447315 | prizepicks | London Humphreys | Recs | over | 0.10666526240833096 | 2026-12-24T00:22:20Z | 2027-01-01T16:00:00.000-05:00 |
| prizepicks|18585118 | prizepicks | Trey McBride | Rec Yards | under | 0.10150113148188666 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18584984 | prizepicks | Josh Jacobs | Rush Yards | under | 0.10046018844190707 | 2026-12-29T12:30:57Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18585115 | prizepicks | Jordyn Tyson | Rec Yards | under | 0.09978315573613428 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584977 | prizepicks | Sean Tucker | Rush Yards | under | 0.08870276940666544 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585129 | prizepicks | Savion Williams | Rec Yards | under | 0.08353988641083787 | 2026-12-29T12:30:57Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18584983 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.0815272441632714 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18585122 | prizepicks | Rome Odunze | Rec Yards | under | 0.0760801358178701 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18585121 | prizepicks | Colston Loveland | Rec Yards | under | 0.07492142813688851 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584982 | prizepicks | D'Andre Swift | Rush Yards | under | 0.07210767716166677 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18585098 | prizepicks | Jordan Addison | Rec Yards | under | 0.06923546761919863 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585119 | prizepicks | Harrison Wallace III | Rec Yards | under | 0.06738841029267262 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18584918 | prizepicks | Anthony Richardson Sr. | Rush Yards | under | 0.06507562416183765 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585097 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.06274089436693986 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584970 | prizepicks | Jordan Mason | Rush Yards | under | 0.05507841183915585 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18578010 | prizepicks | AJ Barner | Rush Yards | over | 0.046345950193172114 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585110 | prizepicks | Emeka Egbuka | Rec Yards | under | 0.04336185690293137 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18543477 | prizepicks | Ashton Gray | Rush Atts | over | 0.03754133995603348 | 2026-12-28T06:10:53Z | 2026-12-29T14:00:00.000-05:00 |
| prizepicks|18584981 | prizepicks | Travis Etienne Jr. | Rush Yards | under | 0.033450565400194865 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
