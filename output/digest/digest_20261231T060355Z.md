# Pipeline Digest -- 2026-12-31T06:03:55Z

## Run summary
- Ingestion: 40534 rows (PrizePicks OK, Underdog OK)
- Estimation: 40534 rows estimated (from 40534 ingested props)
- CLV logging: 3 newly flagged, 0 newly closed, 61 still open (113081 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18634831 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584939 | prizepicks | Tanner McKee | Pass Yards | under | 0.28612520167625843 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584938 | prizepicks | Brock Purdy | Pass Yards | under | 0.2619950034954015 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584929 | prizepicks | Josh Allen | Pass Yards | under | 0.2322257048393822 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18630767 | prizepicks | Jameis Winston | Pass TDs | under | 0.14974980549047645 | 2026-12-31T06:10:49Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584928 | prizepicks | Kirk Cousins | Pass Yards | under | 0.14500266397768447 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678289 | prizepicks | Brock Bowers | Rec Targets | under | 0.14253617269988028 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18634807 | prizepicks | Ladd McConkey | Rec Targets | under | 0.1283404581782418 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18634806 | prizepicks | David Njoku | Rec Targets | under | 0.12727357786860272 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18634814 | prizepicks | Marvin Harrison Jr. | Rec Targets | under | 0.1269672334121511 | 2026-12-30T06:11:29Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18634809 | prizepicks | Quentin Johnston | Rec Targets | under | 0.12346953956028706 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18678310 | prizepicks | Carnell Tate | Rec Targets | under | 0.11704206242540305 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634824 | prizepicks | Pat Bryant | Rec Targets | under | 0.10740276044235608 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18447315 | prizepicks | London Humphreys | Recs | over | 0.10666526240833096 | 2026-12-24T00:22:20Z | 2027-01-01T16:00:00.000-05:00 |
| prizepicks|18634793 | prizepicks | Antonio Williams | Rec Targets | under | 0.10269133253781859 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18585118 | prizepicks | Trey McBride | Rec Yards | under | 0.10150113148188666 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18634812 | prizepicks | Savion Williams | Rec Targets | under | 0.1004298930019063 | 2026-12-30T06:11:29Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18585115 | prizepicks | Jordyn Tyson | Rec Yards | under | 0.09978315573613428 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634830 | prizepicks | Jordan Addison | Rec Targets | under | 0.09315744031928719 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634842 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.0885887157071269 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678271 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.07997467343342612 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18678307 | prizepicks | George Kittle | Rec Targets | under | 0.07774007807239325 | 2026-12-30T22:07:43Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18589495 | prizepicks | Antonio Williams | Recs | under | 0.07584372048531263 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18678275 | prizepicks | Drake London | Rec Targets | under | 0.07202970499996497 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678278 | prizepicks | DJ Moore | Rec Targets | under | 0.07132389258554328 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634828 | prizepicks | Jameson Williams | Rec Targets | under | 0.07068599456840041 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18559971 | prizepicks | Zay Flowers | Recs | under | 0.07019277519405642 | 2026-12-30T06:11:29Z | 2026-12-31T20:15:00.000-05:00 |
| prizepicks|18585098 | prizepicks | Jordan Addison | Rec Yards | under | 0.06923546761919863 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18679301 | prizepicks | Josh Allen | Pass+Rush+Rec TDs | under | 0.06804281687468938 | 2026-12-31T06:10:49Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678276 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.06802536137421933 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585119 | prizepicks | Harrison Wallace III | Rec Yards | under | 0.06738841029267262 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18678292 | prizepicks | Caleb Douglas | Rec Targets | under | 0.0664726577775927 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678287 | prizepicks | Tyler Warren | Rec Targets | under | 0.06638708179167074 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634821 | prizepicks | Rome Odunze | Rec Targets | under | 0.06637188434169983 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18634783 | prizepicks | Ja'Kobi Lane | Rec Targets | under | 0.06565739651466607 | 2026-12-30T06:11:29Z | 2026-12-31T20:15:00.000-05:00 |
| prizepicks|18634841 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.06548051385931919 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678285 | prizepicks | Anthony Gould | Rec Targets | under | 0.06510980457917215 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18590111 | prizepicks | Marvin Harrison Jr. | Recs | under | 0.06501735239842688 | 2026-12-31T06:10:49Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18634833 | prizepicks | Hunter Henry | Rec Targets | under | 0.06497632981683654 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18585097 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.06274089436693986 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678311 | prizepicks | Tony Pollard | Rec Targets | under | 0.06157982882347335 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634818 | prizepicks | Colston Loveland | Rec Targets | under | 0.06139322197753805 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18634834 | prizepicks | Rhamondre Stevenson | Rec Targets | under | 0.05762157490920228 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18577654 | prizepicks | Zach Charbonnet | Recs | under | 0.05658661195592429 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634804 | prizepicks | Xavier Worthy | Rec Targets | over | 0.056207507757705444 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18634802 | prizepicks | Rashee Rice | Rec Targets | under | 0.054570155528606334 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18678293 | prizepicks | Chris Bell | Rec Targets | under | 0.05176242150563182 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634817 | prizepicks | Tetairoa McMillan | Rec Targets | under | 0.05168975455317715 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634825 | prizepicks | RJ Harvey | Rec Targets | under | 0.05051135145325503 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18634838 | prizepicks | Malik Nabers | Rec Targets | under | 0.04779312114012513 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18621698 | prizepicks | Harold Fannin Jr. | Recs | under | 0.04737872483644101 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18578010 | prizepicks | AJ Barner | Rush Yards | over | 0.046345950193172114 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18568528 | prizepicks | David Njoku | Recs | under | 0.04625084822846326 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18678296 | prizepicks | Jordyn Tyson | Rec Targets | under | 0.045465546261617695 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18636406 | prizepicks | Tommy DeVito | Pass TDs | under | 0.04354554852144843 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18634832 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.039234008112806085 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634826 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.03780599889416836 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18634794 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.034400577155736745 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18678309 | prizepicks | Sean Tucker | Rec Targets | under | 0.03325186756105558 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678273 | prizepicks | Trey McBride | Rec Targets | under | 0.032157236402385214 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18623529 | prizepicks | Josh Williams | Recs | under | 0.030608005760875856 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
