# Pipeline Digest -- 2026-12-10T02:54:31Z

## Run summary
- Ingestion: 55826 rows (PrizePicks OK, Underdog OK)
- Estimation: 55826 rows estimated (from 55826 ingested props)
- CLV logging: 44 newly flagged, 0 newly closed, 78 still open (112725 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17949577 | prizepicks | Justin Jefferson | Recs | under | 0.35094246505677495 | 2026-12-08T23:32:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920160 | prizepicks | Justin Herbert | Pass Yards | under | 0.35094246505677495 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920156 | prizepicks | Cam Ward | Pass Yards | under | 0.3074498814254364 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920152 | prizepicks | Joe Milton III | Pass Yards | under | 0.2856961515724393 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920157 | prizepicks | Jared Goff | Pass Yards | under | 0.2718777295038902 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920165 | prizepicks | Josh Allen | Pass Yards | under | 0.2553547802756564 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17947185 | prizepicks | CJ Daniels | Rec Targets | under | 0.25234998292720767 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17947183 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.19833496188813748 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920166 | prizepicks | Jordan Love | Pass Yards | under | 0.1928516291134562 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920149 | prizepicks | Geno Smith | Pass Yards | under | 0.1808895920578959 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18008136 | prizepicks | Ben Yurosek | Rec Yards | over | 0.16596351966716827 | 2026-12-10T03:02:49Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17996318 | prizepicks | Carnell Tate | Rec Targets | under | 0.1530347340771142 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996322 | prizepicks | Xavier Restrepo | Rec Targets | under | 0.1507202014570458 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996280 | prizepicks | David Njoku | Rec Targets | under | 0.13924068254992605 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17996270 | prizepicks | Marvin Harrison Jr. | Rec Targets | under | 0.13342057580127076 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009319 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.12029518766246239 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920953 | prizepicks | Luther Burden III | Rec Yards | under | 0.11896121994784903 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920140 | prizepicks | Fernando Mendoza | Rush Yards | under | 0.11366740510954643 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17996251 | prizepicks | Rome Odunze | Rec Targets | under | 0.10273710474646058 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996281 | prizepicks | Ladd McConkey | Rec Targets | under | 0.10052269185303908 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17947179 | prizepicks | Blake Corum | Rec Targets | under | 0.08527899213139367 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17947181 | prizepicks | Xavier Smith | Rec Targets | under | 0.08477723366635204 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17996237 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.08400673067150399 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920958 | prizepicks | Nico Collins | Rec Yards | under | 0.08257774720811761 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920762 | prizepicks | Quinshon Judkins | Rush Yards | under | 0.08151446984433175 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009320 | prizepicks | Stefon Diggs | Rec Targets | under | 0.07953183937209085 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996735 | prizepicks | Tank Dell | Recs | under | 0.07951580127366664 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17947193 | prizepicks | Rashee Rice | Rec Targets | under | 0.07814340044473567 | 2026-12-08T23:32:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920991 | prizepicks | Tucker Kraft | Rec Yards | under | 0.07789752726301713 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920974 | prizepicks | Jameson Williams | Rec Yards | under | 0.07563901981136212 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920955 | prizepicks | Caleb Douglas | Rec Yards | under | 0.07539446420127793 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996321 | prizepicks | Tony Pollard | Rec Targets | under | 0.0740405001674076 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17923010 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.071351384069258 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920775 | prizepicks | Omarion Hampton | Rush Yards | under | 0.07100204260946685 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17996312 | prizepicks | Bucky Irving | Rec Targets | under | 0.06986835057679064 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920987 | prizepicks | DJ Moore | Rec Yards | under | 0.06757742894414098 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17935552 | prizepicks | Chig Okonkwo | Recs | under | 0.0649145044095828 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17950192 | prizepicks | Jameson Williams | Recs | under | 0.0641837063944587 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996265 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.06224345645532481 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996242 | prizepicks | Zay Flowers | Rec Targets | under | 0.058247809266603556 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17947191 | prizepicks | Josh Downs | Rec Targets | under | 0.05721902066397455 | 2026-12-08T23:32:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009314 | prizepicks | DJ Moore | Rec Targets | under | 0.057135343039032005 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920972 | prizepicks | Amon-Ra St. Brown | Rec Yards | under | 0.05690977900680971 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996323 | prizepicks | Daniel Bellinger | Rec Targets | under | 0.056693546585927845 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996278 | prizepicks | Brock Bowers | Rec Targets | under | 0.05668504960563958 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17947178 | prizepicks | Mike Evans | Rec Targets | under | 0.056304565036846665 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17949576 | prizepicks | Jordan Addison | Recs | under | 0.05360126552906175 | 2026-12-08T23:32:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920766 | prizepicks | Breece Hall | Rush Yards | under | 0.05350806123080798 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996299 | prizepicks | Breece Hall | Rec Targets | under | 0.05318848476410276 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17971338 | prizepicks | Elic Ayomanor | Recs | under | 0.05307060813585185 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996309 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.05230197573108475 | 2026-12-10T03:02:49Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17996268 | prizepicks | Jameson Williams | Rec Targets | under | 0.05042947191201297 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009321 | prizepicks | Treylon Burks | Rec Targets | under | 0.05030867886816226 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996310 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.04944836776203465 | 2026-12-10T03:02:49Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17956744 | prizepicks | Zach Charbonnet | Recs | under | 0.04658615562328716 | 2026-12-10T03:02:49Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17996274 | prizepicks | Tyler Warren | Rec Targets | under | 0.046585818947382784 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996319 | prizepicks | Elic Ayomanor | Rec Targets | under | 0.0455555331816061 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009304 | prizepicks | Christian Watson | Rec Targets | under | 0.0435054019343637 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17947194 | prizepicks | Travis Kelce | Rec Targets | under | 0.04293195022136442 | 2026-12-08T23:32:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996250 | prizepicks | Luther Burden III | Rec Targets | under | 0.042346458130820164 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920136 | prizepicks | Jared Goff | Rush Yards | over | 0.041651522462213486 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17935490 | prizepicks | Austin Ekeler | Recs | under | 0.040210076007611506 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996255 | prizepicks | Jack Endries | Rec Targets | under | 0.039627061910625816 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17923016 | prizepicks | Romeo Doubs | Rec Targets | under | 0.03937850302549195 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|18006355 | prizepicks | Luther Burden III | Recs | under | 0.03923787398024425 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996302 | prizepicks | Saquon Barkley | Rec Targets | under | 0.038168481943823496 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996300 | prizepicks | DeVonta Smith | Rec Targets | under | 0.03686040970378868 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009307 | prizepicks | Tucker Kraft | Rec Targets | under | 0.03587806574076002 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17996247 | prizepicks | Tetairoa McMillan | Rec Targets | under | 0.03539406173513704 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009309 | prizepicks | Tank Dell | Rec Targets | under | 0.035089186633105895 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996272 | prizepicks | Jonathan Taylor | Rec Targets | under | 0.03472489578707216 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009306 | prizepicks | Josh Jacobs | Rec Targets | under | 0.031928855887642604 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920134 | prizepicks | Jacoby Brissett | Rush Yards | over | 0.03166456914628313 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009305 | prizepicks | Matthew Golden | Rec Targets | under | 0.03151997024043962 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17996235 | prizepicks | Bijan Robinson | Rec Targets | under | 0.03146452583403758 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996301 | prizepicks | Makai Lemon | Rec Targets | under | 0.03143463885419562 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920779 | prizepicks | James Cook III | Rush Yards | under | 0.031105737120982746 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920776 | prizepicks | Ashton Jeanty | Rush Yards | under | 0.03051006427835934 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
