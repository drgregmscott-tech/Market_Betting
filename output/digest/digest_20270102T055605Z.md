# Pipeline Digest -- 2027-01-02T05:56:05Z

## Run summary
- Ingestion: 57049 rows (PrizePicks OK, Underdog OK)
- Estimation: 57049 rows estimated (from 57049 ingested props)
- CLV logging: 28 newly flagged, 0 newly closed, 90 still open (113121 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18585096 | prizepicks | Justin Jefferson | Rec Yards | under | 0.35094246505677495 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18728919 | prizepicks | Ashton Jeanty | Rush TDs | under | 0.35094246505677495 | 2027-01-02T06:03:34Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18584939 | prizepicks | Tanner McKee | Pass Yards | under | 0.28612520167625843 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18741082 | prizepicks | Kaelon Black | Fantasy Score | under | 0.26451724649829267 | 2027-01-02T06:03:34Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18584938 | prizepicks | Brock Purdy | Pass Yards | under | 0.2619950034954015 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18720058 | prizepicks | KaVontae Turpin | Recs | under | 0.2332696797549797 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584929 | prizepicks | Josh Allen | Pass Yards | under | 0.2322257048393822 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584748 | prizepicks | Justin Tucker | FG Made | under | 0.1915320163715707 | 2027-01-02T06:03:34Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18728921 | prizepicks | Chuba Hubbard | Rush TDs | over | 0.19048115884256211 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18725364 | prizepicks | Brevyn Spann-Ford | Rec Targets | under | 0.18910739849680414 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18703139 | prizepicks | Shedeur Sanders | INT | under | 0.16498726929582175 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18630767 | prizepicks | Jameis Winston | Pass TDs | under | 0.14974980549047645 | 2026-12-31T06:10:49Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18725379 | prizepicks | Elic Ayomanor | Rec Targets | under | 0.14512313632430973 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584928 | prizepicks | Kirk Cousins | Pass Yards | under | 0.14500266397768447 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678289 | prizepicks | Brock Bowers | Rec Targets | under | 0.14253617269988028 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18634123 | prizepicks | Jared Goff | INT | under | 0.1418727931192567 | 2027-01-01T12:47:41Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18707833 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.13817055100452547 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18725378 | prizepicks | Calvin Ridley | Rec Targets | under | 0.13751193600434652 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18725367 | prizepicks | Ryan Flournoy | Rec Targets | under | 0.13016690143452425 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634807 | prizepicks | Ladd McConkey | Rec Targets | under | 0.1283404581782418 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18741433 | prizepicks | Tommy Tremble | Rec Targets | under | 0.12790707024977843 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634806 | prizepicks | David Njoku | Rec Targets | under | 0.12727357786860272 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18725366 | prizepicks | KaVontae Turpin | Rec Targets | under | 0.1269807793733424 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18702553 | prizepicks | Ben Shelton | Total Games | over | 0.12448656919119416 | 2027-01-01T12:47:41Z | 2027-01-02T05:30:00.000-05:00 |
| prizepicks|18634809 | prizepicks | Quentin Johnston | Rec Targets | under | 0.12346953956028706 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18725381 | prizepicks | Xavier Restrepo | Rec Targets | under | 0.11612898556173334 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18590536 | prizepicks | Matthew Stafford | INT | over | 0.11398635286690839 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634824 | prizepicks | Pat Bryant | Rec Targets | under | 0.10740276044235608 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18634793 | prizepicks | Antonio Williams | Rec Targets | under | 0.10269133253781859 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18719657 | prizepicks | Yulia Putintseva | Total Games Won | over | 0.1009816808912779 | 2027-01-02T06:03:34Z | 2027-01-02T04:00:00.000-05:00 |
| prizepicks|18634812 | prizepicks | Savion Williams | Rec Targets | under | 0.1004298930019063 | 2026-12-30T06:11:29Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18585115 | prizepicks | Jordyn Tyson | Rec Yards | under | 0.09978315573613428 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634830 | prizepicks | Jordan Addison | Rec Targets | under | 0.09315744031928719 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18707825 | prizepicks | Jonnu Smith | Rec Targets | under | 0.09229037380256022 | 2027-01-01T12:47:41Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18584977 | prizepicks | Sean Tucker | Rush Yards | under | 0.08870276940666544 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634842 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.0885887157071269 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18584534 | prizepicks | Justin Herbert | INT | over | 0.08525589852346327 | 2027-01-02T06:03:34Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18725358 | prizepicks | Reggie Virgil | Rec Targets | under | 0.085204493685058 | 2027-01-02T06:03:34Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18583931 | prizepicks | Jayden Daniels | INT | under | 0.08011977367363576 | 2027-01-02T06:03:34Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18678271 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.07997467343342612 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18589495 | prizepicks | Antonio Williams | Recs | under | 0.07584372048531263 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18585121 | prizepicks | Colston Loveland | Rec Yards | under | 0.07492142813688851 | 2026-12-29T12:30:57Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18678275 | prizepicks | Drake London | Rec Targets | under | 0.07202970499996497 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585098 | prizepicks | Jordan Addison | Rec Yards | under | 0.06923546761919863 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18643676 | prizepicks | George Kittle | Recs | under | 0.06879570360003451 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18679301 | prizepicks | Josh Allen | Pass+Rush+Rec TDs | under | 0.06804281687468938 | 2026-12-31T06:10:49Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678276 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.06802536137421933 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18585119 | prizepicks | Harrison Wallace III | Rec Yards | under | 0.06738841029267262 | 2026-12-29T12:30:57Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18728920 | prizepicks | Bijan Robinson | Rush TDs | under | 0.0671339785843943 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18725365 | prizepicks | George Pickens | Rec Targets | under | 0.0669748173595286 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678292 | prizepicks | Caleb Douglas | Rec Targets | under | 0.0664726577775927 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678287 | prizepicks | Tyler Warren | Rec Targets | under | 0.06638708179167074 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634821 | prizepicks | Rome Odunze | Rec Targets | under | 0.06637188434169983 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18725362 | prizepicks | Zachariah Branch | Rec Targets | under | 0.06600368632584197 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634841 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.06548051385931919 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18707856 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.06545222043574384 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678285 | prizepicks | Anthony Gould | Rec Targets | under | 0.06510980457917215 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18590111 | prizepicks | Marvin Harrison Jr. | Recs | under | 0.06501735239842688 | 2026-12-31T06:10:49Z | 2027-01-04T20:15:00.000-05:00 |
| prizepicks|18634833 | prizepicks | Hunter Henry | Rec Targets | under | 0.06497632981683654 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18702555 | prizepicks | Ben Shelton | Total Games Won | over | 0.0644383812167425 | 2027-01-01T12:47:41Z | 2027-01-02T05:30:00.000-05:00 |
| prizepicks|18585097 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.06274089436693986 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18728922 | prizepicks | Blake Corum | Rush TDs | under | 0.06225570930536173 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18678311 | prizepicks | Tony Pollard | Rec Targets | under | 0.06157982882347335 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634818 | prizepicks | Colston Loveland | Rec Targets | under | 0.06139322197753805 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18724958 | prizepicks | Colston Loveland | Recs | under | 0.0596433320354578 | 2027-01-02T06:03:34Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18719706 | prizepicks | Laura Samson | Total Games Won | over | 0.058180211009647764 | 2027-01-02T06:03:34Z | 2027-01-02T01:30:00.000-05:00 |
| prizepicks|18634834 | prizepicks | Rhamondre Stevenson | Rec Targets | under | 0.05762157490920228 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18577654 | prizepicks | Zach Charbonnet | Recs | under | 0.05658661195592429 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18707848 | prizepicks | Tyrone Tracy Jr. | Rec Targets | under | 0.0551017421232336 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634802 | prizepicks | Rashee Rice | Rec Targets | under | 0.054570155528606334 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18678293 | prizepicks | Chris Bell | Rec Targets | under | 0.05176242150563182 | 2026-12-30T22:07:43Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634817 | prizepicks | Tetairoa McMillan | Rec Targets | under | 0.05168975455317715 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634825 | prizepicks | RJ Harvey | Rec Targets | under | 0.05051135145325503 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18705010 | prizepicks | Cyrus Allen | Recs | under | 0.048841643128553436 | 2027-01-02T06:03:34Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18634838 | prizepicks | Malik Nabers | Rec Targets | under | 0.04779312114012513 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18621698 | prizepicks | Harold Fannin Jr. | Recs | under | 0.04737872483644101 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18662797 | prizepicks | Ashton Dulin | Recs | under | 0.04660085057505281 | 2027-01-02T06:03:34Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18578010 | prizepicks | AJ Barner | Rush Yards | over | 0.046345950193172114 | 2026-12-29T12:30:57Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18568528 | prizepicks | David Njoku | Recs | under | 0.04625084822846326 | 2026-12-30T06:11:29Z | 2027-01-02T20:00:00.000-05:00 |
| prizepicks|18725370 | prizepicks | Josh Cameron | Rec Targets | under | 0.04447847832009988 | 2027-01-02T06:03:34Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18719655 | prizepicks | Coco Gauff | Total Games | over | 0.04406987090833592 | 2027-01-02T06:03:34Z | 2027-01-02T04:00:00.000-05:00 |
| prizepicks|18636406 | prizepicks | Tommy DeVito | Pass TDs | under | 0.04354554852144843 | 2026-12-30T06:11:29Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18634832 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.039234008112806085 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18634826 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.03780599889416836 | 2026-12-30T06:11:29Z | 2027-01-03T16:25:00.000-05:00 |
| prizepicks|18720326 | prizepicks | Zion Suzuki | Goalie Saves | under | 0.037335656027203346 | 2027-01-02T06:03:34Z | 2027-01-02T12:30:00.000-05:00 |
| prizepicks|18707858 | prizepicks | Josh Williams | Rec Targets | under | 0.035943918040011624 | 2027-01-01T12:47:41Z | 2027-01-03T13:00:00.000-05:00 |
| prizepicks|18741436 | prizepicks | Troy Franklin | Rec Targets | under | 0.034626540911529835 | 2027-01-02T06:03:34Z | 2027-01-03T20:20:00.000-05:00 |
| prizepicks|18634794 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.034400577155736745 | 2026-12-30T06:11:29Z | 2027-01-02T16:30:00.000-05:00 |
| prizepicks|18678273 | prizepicks | Trey McBride | Rec Targets | under | 0.032157236402385214 | 2026-12-30T22:07:43Z | 2027-01-03T16:05:00.000-05:00 |
| prizepicks|18623529 | prizepicks | Josh Williams | Recs | under | 0.030608005760875856 | 2026-12-30T06:11:29Z | 2027-01-03T13:00:00.000-05:00 |
