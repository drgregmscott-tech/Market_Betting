# Pipeline Digest -- 2026-12-03T18:03:26Z

## Run summary
- Ingestion: 54351 rows (PrizePicks OK, Underdog OK)
- Estimation: 54351 rows estimated (from 54351 ingested props)
- CLV logging: 12 newly flagged, 0 newly closed, 30 still open (112558 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17657984 | prizepicks | Justin Jefferson | Rec Yards | under | 0.35094246505677495 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17656899 | prizepicks | Sam Darnold | Pass Yards | under | 0.26461641921286394 | 2026-12-02T13:55:39Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17661744 | prizepicks | Eddy Pineiro | Kicking Points | under | 0.2578865324737988 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17702263 | prizepicks | Cam Ward | Pass Attempts | under | 0.18136797390385717 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17710805 | prizepicks | Jordan Mason | Rush+Rec Yds | under | 0.17341468347755395 | 2026-12-03T18:09:26Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17790720 | prizepicks | Bo Nix | Pass+Rush+Rec TDs | under | 0.16866631931358056 | 2026-12-03T18:09:26Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17657978 | prizepicks | Kyle Pitts Sr. | Rec Yards | under | 0.165521540832554 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657001 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.14452692146395651 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657980 | prizepicks | Trey McBride | Rec Yards | under | 0.1391098088703785 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17790724 | prizepicks | Sam Darnold | Pass TDs | under | 0.11470970554343263 | 2026-12-03T18:09:26Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17702743 | prizepicks | Javonte Williams | Rush TDs | over | 0.11139339194748199 | 2026-12-03T18:09:26Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17790722 | prizepicks | Shedeur Sanders | Pass TDs | under | 0.1039624427374658 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657012 | prizepicks | Luther Burden III | Rec Yards | under | 0.09908746951324798 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17673850 | prizepicks | Jared Goff | Pass Attempts | under | 0.09796310703162991 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17708900 | prizepicks | Colby Parkinson | Rec Targets | under | 0.09012747067235971 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17708896 | prizepicks | Rashee Rice | Rec Targets | under | 0.08555069413941696 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17678450 | prizepicks | J'Koby Williams | Rush Atts | under | 0.07645559656476264 | 2026-12-02T13:55:39Z | 2026-12-04T20:00:00.000-05:00 |
| prizepicks|17708897 | prizepicks | Travis Kelce | Rec Targets | under | 0.07595901195560617 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17708901 | prizepicks | Xavier Smith | Rec Targets | under | 0.07455713208913517 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17656867 | prizepicks | Jared Goff | Rush Yards | over | 0.06455813972934032 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17790719 | prizepicks | Caleb Williams | Pass+Rush+Rec TDs | under | 0.06246643157136267 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657709 | prizepicks | Arch Manning | Rush Atts | under | 0.05887925882827383 | 2026-12-03T18:09:26Z | 2026-12-05T16:00:00.000-05:00 |
| prizepicks|17791998 | prizepicks | Jonnu Smith | Rec Targets | over | 0.05471602794972552 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17662994 | prizepicks | Thomas Castellanos | Pass Comp | under | 0.04792075870241519 | 2026-12-02T13:55:39Z | 2026-12-04T20:00:00.000-05:00 |
| prizepicks|17662979 | prizepicks | Anthony Woods | Rush Atts | over | 0.04778129629222283 | 2026-12-02T13:55:39Z | 2026-12-05T20:00:00.000-05:00 |
| prizepicks|17656997 | prizepicks | Luther Burden III | Rush Yards | over | 0.04649877570979133 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17708905 | prizepicks | Tyler Higbee | Rec Targets | under | 0.04514682241935486 | 2026-12-02T13:55:39Z | 2026-12-03T20:15:00.000-05:00 |
| prizepicks|17707760 | prizepicks | Clint Walker | Rec Yards | over | 0.03773583755034249 | 2026-12-02T13:55:39Z | 2026-12-05T12:00:00.000-05:00 |
| prizepicks|17657007 | prizepicks | DJ Moore | Rush Yards | over | 0.033832892766232914 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17662457 | prizepicks | Josh Hoover | Rush Atts | under | 0.031749451419952224 | 2026-12-03T18:09:26Z | 2026-12-05T20:00:00.000-05:00 |
