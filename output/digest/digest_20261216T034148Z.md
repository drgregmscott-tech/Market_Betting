# Pipeline Digest -- 2026-12-16T03:41:48Z

## Run summary
- Ingestion: 28709 rows (PrizePicks OK, Underdog OK)
- Estimation: 28709 rows estimated (from 28709 ingested props)
- CLV logging: 56 newly flagged, 0 newly closed, 57 still open (112807 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18182197 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18145197 | prizepicks | Cam Ward | Pass Yards | under | 0.306257943387648 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145199 | prizepicks | Jacoby Brissett | Pass Yards | under | 0.21592275469002675 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145195 | prizepicks | Sam Darnold | Pass Yards | under | 0.20399193485576483 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18145992 | prizepicks | Stefon Diggs | Rec Yards | under | 0.18052645338946183 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18152387 | prizepicks | Rome Odunze | Rec Targets | under | 0.17283397521899513 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18004473 | prizepicks | Addison Ostrenga | Rec Yards | over | 0.16387274265154206 | 2026-12-12T05:52:36Z | 2026-12-19T12:00:00.000-05:00 |
| prizepicks|18182192 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.16108317645381875 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18147018 | prizepicks | David Njoku | Rec Targets | under | 0.14657172470332003 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18145978 | prizepicks | Emeka Egbuka | Rec Yards | under | 0.1271058884316093 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18195129 | prizepicks | Luke Farrell | Rec Yards | over | 0.12566610109247567 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18145187 | prizepicks | Fernando Mendoza | Rush Yards | under | 0.11367630058917522 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18182195 | prizepicks | Jordan Addison | Rec Targets | under | 0.10460418778763991 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18151618 | prizepicks | Patrick Mahomes | Pass Attempts | under | 0.10376901448626075 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18145969 | prizepicks | Tyler Warren | Rec Yards | under | 0.09850035365214882 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182190 | prizepicks | Colby Parkinson | Rec Targets | under | 0.09744440576774072 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18145172 | prizepicks | Anthony Richardson Sr. | Rush Yards | under | 0.09219510262496111 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18195131 | prizepicks | Efton Chism III | Rec Yards | over | 0.09163869595842755 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18145976 | prizepicks | Jordyn Tyson | Rec Yards | under | 0.08916352240853098 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18147016 | prizepicks | Mike Evans | Rec Targets | under | 0.08779740017097415 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18195007 | prizepicks | Pat Bryant | Rec Targets | under | 0.08618570152039906 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18145994 | prizepicks | Trey McBride | Rec Yards | under | 0.0827542163214321 | 2026-12-16T03:50:15Z | 2026-12-20T16:05:00.000-05:00 |
| prizepicks|18182222 | prizepicks | Hunter Henry | Rec Targets | under | 0.07723249253087527 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18166323 | prizepicks | Javonte Williams | Rush TDs | over | 0.07607774547339885 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18195130 | prizepicks | Oronde Gadsden II | Rec Yards | over | 0.07022501339148812 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18145991 | prizepicks | Kyle Pitts Sr. | Rec Yards | under | 0.06752620331223247 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182204 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.06663583756294456 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18108615 | prizepicks | PJ Martin | Rush Atts | under | 0.06659251354351003 | 2026-12-16T03:50:15Z | 2026-12-16T19:30:00.000-05:00 |
| prizepicks|18147014 | prizepicks | Deebo Samuel Sr. | Rec Targets | under | 0.06644616319857732 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18182211 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.05918764845993307 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18195001 | prizepicks | Quentin Johnston | Rec Targets | under | 0.05594405942436598 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18152383 | prizepicks | Khalil Shakir | Rec Targets | under | 0.0559426117362295 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18145972 | prizepicks | Nico Collins | Rec Yards | under | 0.054349887193952395 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145352 | prizepicks | Jonathan Taylor | Rush Yards | under | 0.053991030528435124 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|17988975 | prizepicks | Turbo Richard | Rush Atts | under | 0.04952415260895371 | 2026-12-16T03:50:15Z | 2026-12-18T20:00:00.000-05:00 |
| prizepicks|18157603 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.04875674292755616 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18182193 | prizepicks | Tyler Higbee | Rec Targets | under | 0.048377469374452975 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18182200 | prizepicks | CeeDee Lamb | Rec Targets | under | 0.04628906896648033 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18157601 | prizepicks | Jaxon Smith-Njigba | Recs | under | 0.046170438377052814 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18145353 | prizepicks | Tony Pollard | Rush Yards | under | 0.04599577189401105 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18152386 | prizepicks | Luther Burden III | Rec Targets | under | 0.04534025786566798 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18182223 | prizepicks | Rhamondre Stevenson | Rec Targets | under | 0.04475981970475851 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18147020 | prizepicks | Omarion Hampton | Rec Targets | under | 0.04315879677755563 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18147032 | prizepicks | Mike Evans | Recs | under | 0.042646640202055996 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18145995 | prizepicks | Jaylen Waddle | Rec Yards | under | 0.04191981777486209 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18147015 | prizepicks | George Kittle | Rec Targets | under | 0.04023629417030761 | 2026-12-16T03:50:15Z | 2026-12-17T20:15:00.000-05:00 |
| prizepicks|18145997 | prizepicks | Brock Bowers | Rec Yards | under | 0.04014696631100678 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18182219 | prizepicks | Xavier Worthy | Rec Targets | over | 0.03947369408677859 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18152380 | prizepicks | Dawson Knox | Rec Targets | under | 0.03675123610720965 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18182198 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.03645146321267834 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18195010 | prizepicks | Luther Burden III | Rush Yards | over | 0.035303000815013585 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18145181 | prizepicks | Shedeur Sanders | Rush Yards | under | 0.0342332305684242 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18194998 | prizepicks | Brock Bowers | Rec Targets | under | 0.03389869318745142 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18157604 | prizepicks | DeVonta Smith | Rec Targets | under | 0.03359846945862455 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18145354 | prizepicks | Woody Marks | Rush Yards | under | 0.03266327838291516 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18196473 | prizepicks | Shuai Zhang | Break Points Won | under | 0.03200982584126233 | 2026-12-16T03:50:15Z | 2026-12-16T05:10:00.000-05:00 |
| prizepicks|18182215 | prizepicks | Josh Downs | Rec Targets | under | 0.030244093789787985 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
