# Pipeline Digest -- 2026-12-19T04:57:56Z

## Run summary
- Ingestion: 45161 rows (PrizePicks OK, Underdog OK)
- Estimation: 45161 rows estimated (from 45161 ingested props)
- CLV logging: 18 newly flagged, 0 newly closed, 80 still open (112864 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18182197 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18145197 | prizepicks | Cam Ward | Pass Yards | under | 0.306257943387648 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145199 | prizepicks | Jacoby Brissett | Pass Yards | under | 0.21592275469002675 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18301524 | prizepicks | Anthony Richardson Sr. | Pass+Rush+Rec TDs | under | 0.17900527016291412 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18301525 | prizepicks | Jayden Daniels | Pass+Rush+Rec TDs | under | 0.17570410983858686 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18152387 | prizepicks | Rome Odunze | Rec Targets | under | 0.17283397521899513 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18263283 | prizepicks | Deion Burks | Rec Targets | under | 0.16773207363173637 | 2026-12-18T05:11:00Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18004473 | prizepicks | Addison Ostrenga | Rec Yards | over | 0.16387274265154206 | 2026-12-12T05:52:36Z | 2026-12-19T12:00:00.000-05:00 |
| prizepicks|18182192 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.16108317645381875 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18170705 | prizepicks | Fernando Mendoza | Pass Attempts | under | 0.16045234085027327 | 2026-12-16T15:28:22Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18240041 | prizepicks | Sam Roush | Rec Targets | under | 0.15490762359314403 | 2026-12-16T23:08:08Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18240074 | prizepicks | Anthony Gould | Rec Targets | under | 0.15175106401704352 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240047 | prizepicks | Drake London | Rec Targets | under | 0.1450788221945828 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240095 | prizepicks | Xavier Restrepo | Rec Targets | under | 0.1418466218247002 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18307823 | prizepicks | Jonathan Taylor | Rec Targets | under | 0.13812721645974213 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240096 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.11866483853346466 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145187 | prizepicks | Fernando Mendoza | Rush Yards | under | 0.11367630058917522 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18307814 | prizepicks | Tommy Tremble | Rec Targets | under | 0.11279387835752797 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18301522 | prizepicks | Josh Allen | Pass+Rush+Rec TDs | under | 0.10497264556541708 | 2026-12-19T05:05:55Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18182195 | prizepicks | Jordan Addison | Rec Targets | under | 0.10460418778763991 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18151618 | prizepicks | Patrick Mahomes | Pass Attempts | under | 0.10376901448626075 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18240066 | prizepicks | Savion Williams | Rec Targets | under | 0.1014310971422806 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240049 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.10068059591340395 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145969 | prizepicks | Tyler Warren | Rec Yards | under | 0.09850035365214882 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182190 | prizepicks | Colby Parkinson | Rec Targets | under | 0.09744440576774072 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18195131 | prizepicks | Efton Chism III | Rec Yards | over | 0.09163869595842755 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18307837 | prizepicks | Josh Williams | Rec Targets | under | 0.0894229106230976 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145976 | prizepicks | Jordyn Tyson | Rec Yards | under | 0.08916352240853098 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18195007 | prizepicks | Pat Bryant | Rec Targets | under | 0.08618570152039906 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18301811 | prizepicks | Jordan Love | Pass TDs | under | 0.07957136448448321 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240097 | prizepicks | Stefon Diggs | Rec Targets | under | 0.07895493635086603 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18166323 | prizepicks | Javonte Williams | Rush TDs | over | 0.07607774547339885 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18301818 | prizepicks | Andy Dalton | Pass TDs | under | 0.07291508887853748 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18009950 | prizepicks | Thomas Castellanos | Rush Atts | under | 0.07244410439971727 | 2026-12-16T23:08:08Z | 2026-12-19T19:30:00.000-05:00 |
| prizepicks|18307834 | prizepicks | Caleb Douglas | Rec Targets | under | 0.06878203076229683 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240042 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.06746767903382611 | 2026-12-16T23:08:08Z | 2026-12-20T16:05:00.000-05:00 |
| prizepicks|18182204 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.06663583756294456 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18240045 | prizepicks | Trey McBride | Rec Targets | under | 0.06602243770873195 | 2026-12-16T23:08:08Z | 2026-12-20T16:05:00.000-05:00 |
| prizepicks|18307819 | prizepicks | KC Concepcion Jr. | Rec Targets | under | 0.06361431452039124 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18307833 | prizepicks | Max Klare | Rec Targets | under | 0.06135251564837252 | 2026-12-19T05:05:55Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18263299 | prizepicks | Jalen McMillan | Rec Targets | under | 0.061091818701507594 | 2026-12-18T05:11:00Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145986 | prizepicks | Caleb Douglas | Rec Yards | under | 0.06036257399654088 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240070 | prizepicks | Marvin Harrison Jr. | Rec Targets | under | 0.06027862107116022 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18300230 | prizepicks | Bernd Leno | Goalie Saves | under | 0.05956630725325884 | 2026-12-19T05:05:55Z | 2026-12-19T10:00:00.000-05:00 |
| prizepicks|18240064 | prizepicks | Matthew Golden | Rec Targets | under | 0.05956219281848585 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18301807 | prizepicks | Shedeur Sanders | Pass TDs | under | 0.05951688185218518 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182211 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.05918764845993307 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18152383 | prizepicks | Khalil Shakir | Rec Targets | under | 0.0559426117362295 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18145972 | prizepicks | Nico Collins | Rec Yards | under | 0.054349887193952395 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145352 | prizepicks | Jonathan Taylor | Rush Yards | under | 0.053991030528435124 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240062 | prizepicks | Christian Watson | Rec Targets | under | 0.04923121151690435 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240063 | prizepicks | Jonnu Smith | Rec Targets | under | 0.04919363360865203 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18263298 | prizepicks | Emeka Egbuka | Rec Targets | under | 0.04779729369945784 | 2026-12-18T05:11:00Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240076 | prizepicks | Tyler Warren | Rec Targets | under | 0.04745433932992138 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18263300 | prizepicks | Ted Hurst III | Rec Targets | under | 0.046685593538956405 | 2026-12-18T05:11:00Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182200 | prizepicks | CeeDee Lamb | Rec Targets | under | 0.04628906896648033 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18240093 | prizepicks | Elic Ayomanor | Rec Targets | under | 0.046156410516430046 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18152386 | prizepicks | Luther Burden III | Rec Targets | under | 0.04534025786566798 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18240061 | prizepicks | Jack Endries | Rec Targets | under | 0.0445122931701154 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18307816 | prizepicks | Mitchell Evans | Rec Targets | under | 0.04260122068794314 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145995 | prizepicks | Jaylen Waddle | Rec Yards | under | 0.04191981777486209 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18240040 | prizepicks | Kalif Raymond | Rec Targets | under | 0.04086477487190565 | 2026-12-16T23:08:08Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18145997 | prizepicks | Brock Bowers | Rec Yards | under | 0.04014696631100678 | 2026-12-16T03:50:15Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18004378 | prizepicks | George MacIntyre | Rush Yards | over | 0.03975662338430941 | 2026-12-16T23:08:08Z | 2026-12-19T12:00:00.000-05:00 |
| prizepicks|18240053 | prizepicks | Jonathon Brooks | Rec Targets | under | 0.039521417625337674 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182219 | prizepicks | Xavier Worthy | Rec Targets | over | 0.03947369408677859 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
| prizepicks|18240065 | prizepicks | Josh Jacobs | Rec Targets | under | 0.03918532528792207 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240071 | prizepicks | Nico Collins | Rec Targets | under | 0.03838351119038175 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240055 | prizepicks | Tetairoa McMillan | Rec Targets | under | 0.03829800889484647 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18307838 | prizepicks | Tony Pollard | Rec Targets | under | 0.03684617894371178 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182198 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.03645146321267834 | 2026-12-16T03:50:15Z | 2026-12-20T20:20:00.000-05:00 |
| prizepicks|18181886 | prizepicks | Tyler Higbee | Recs | under | 0.03547278482013172 | 2026-12-18T05:11:00Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18195010 | prizepicks | Luther Burden III | Rush Yards | over | 0.035303000815013585 | 2026-12-16T03:50:15Z | 2026-12-19T20:20:00.000-05:00 |
| prizepicks|18301815 | prizepicks | Spencer Rattler | Pass TDs | under | 0.03521609427756156 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18240075 | prizepicks | Laquon Treadwell | Rec Targets | under | 0.03494480379509379 | 2026-12-16T23:08:08Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18145181 | prizepicks | Shedeur Sanders | Rush Yards | under | 0.0342332305684242 | 2026-12-16T03:50:15Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18157604 | prizepicks | DeVonta Smith | Rec Targets | under | 0.03359846945862455 | 2026-12-16T03:50:15Z | 2026-12-19T17:00:00.000-05:00 |
| prizepicks|18263282 | prizepicks | Adam Trautman | Rec Targets | under | 0.032049727333752 | 2026-12-18T05:11:00Z | 2026-12-20T16:25:00.000-05:00 |
| prizepicks|18307820 | prizepicks | Dylan Sampson | Rec Targets | under | 0.03165486960350694 | 2026-12-19T05:05:55Z | 2026-12-20T13:00:00.000-05:00 |
| prizepicks|18182215 | prizepicks | Josh Downs | Rec Targets | under | 0.030244093789787985 | 2026-12-16T03:50:15Z | 2026-12-21T20:15:00.000-05:00 |
