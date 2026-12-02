# Pipeline Digest -- 2026-12-02T13:49:39Z

## Run summary
- Ingestion: 39463 rows (PrizePicks OK, Underdog OK)
- Estimation: 39463 rows estimated (from 39463 ingested props)
- CLV logging: 31 newly flagged, 0 newly closed, 31 still open (112546 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17656884 | prizepicks | Justin Herbert | Pass Yards | under | 0.35094246505677495 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657984 | prizepicks | Justin Jefferson | Rec Yards | under | 0.35094246505677495 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17707986 | prizepicks | Matheus Pereira | Shots | under | 0.3212546828290267 | 2026-12-02T13:55:39Z | 2026-12-02T19:30:00.000-05:00 |
| prizepicks|17656899 | prizepicks | Sam Darnold | Pass Yards | under | 0.26461641921286394 | 2026-12-02T13:55:39Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17708903 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.22352493225257242 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17657978 | prizepicks | Kyle Pitts Sr. | Rec Yards | under | 0.165521540832554 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657005 | prizepicks | Jonah Coleman | Rush Yards | under | 0.16470731122924287 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17657001 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.14452692146395651 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657980 | prizepicks | Trey McBride | Rec Yards | under | 0.1391098088703785 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17656870 | prizepicks | Kyle McCord | Rush Yards | under | 0.10013107590944159 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17657012 | prizepicks | Luther Burden III | Rec Yards | under | 0.09908746951324798 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17708900 | prizepicks | Colby Parkinson | Rec Targets | under | 0.09012747067235971 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17708896 | prizepicks | Rashee Rice | Rec Targets | under | 0.08555069413941696 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17657958 | prizepicks | Chig Okonkwo | Rec Yards | under | 0.08012814443644045 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657982 | prizepicks | Jaylen Waddle | Rec Yards | under | 0.07798998751829089 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17678450 | prizepicks | J'Koby Williams | Rush Atts | under | 0.07645559656476264 | 2026-12-02T13:55:39Z | 2026-12-04T20:00:00.000-05:00 |
| prizepicks|17708897 | prizepicks | Travis Kelce | Rec Targets | under | 0.07595901195560617 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17708901 | prizepicks | Xavier Smith | Rec Targets | under | 0.07455713208913517 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17657968 | prizepicks | Ja'Marr Chase | Rec Yards | under | 0.06670484560349543 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657967 | prizepicks | Ladd McConkey | Rec Yards | under | 0.06579092539584941 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17656867 | prizepicks | Jared Goff | Rush Yards | over | 0.06455813972934032 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657000 | prizepicks | Quinshon Judkins | Rush Yards | under | 0.06091838049717491 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657985 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.05188248698077724 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17657961 | prizepicks | Matthew Golden | Rec Yards | under | 0.050265722085530484 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17662994 | prizepicks | Thomas Castellanos | Pass Comp | under | 0.04792075870241519 | 2026-12-02T13:55:39Z | 2026-12-04T20:00:00.000-05:00 |
| prizepicks|17662979 | prizepicks | Anthony Woods | Rush Atts | over | 0.04778129629222283 | 2026-12-02T13:55:39Z | 2026-12-05T20:00:00.000-05:00 |
| prizepicks|17656997 | prizepicks | Luther Burden III | Rush Yards | over | 0.04649877570979133 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17708905 | prizepicks | Tyler Higbee | Rec Targets | under | 0.04514682241935486 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17707760 | prizepicks | Clint Walker | Rec Yards | over | 0.03773583755034249 | 2026-12-02T13:55:39Z | 2026-12-05T12:00:00.000-05:00 |
| prizepicks|17657970 | prizepicks | Mike Evans | Rec Yards | under | 0.03602129478082006 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657007 | prizepicks | DJ Moore | Rush Yards | over | 0.033832892766232914 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
