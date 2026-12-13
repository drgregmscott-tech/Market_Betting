# Pipeline Digest -- 2026-12-13T13:13:42Z

## Run summary
- Ingestion: 37728 rows (PrizePicks OK, Underdog OK)
- Estimation: 37728 rows estimated (from 37728 ingested props)
- CLV logging: 2 newly flagged, 0 newly closed, 80 still open (112747 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17920160 | prizepicks | Justin Herbert | Pass Yards | under | 0.35094246505677495 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920156 | prizepicks | Cam Ward | Pass Yards | under | 0.3074498814254364 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920152 | prizepicks | Joe Milton III | Pass Yards | under | 0.2856961515724393 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920157 | prizepicks | Jared Goff | Pass Yards | under | 0.2718777295038902 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920165 | prizepicks | Josh Allen | Pass Yards | under | 0.2553547802756564 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17947185 | prizepicks | CJ Daniels | Rec Targets | under | 0.25234998292720767 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920164 | prizepicks | J.J. McCarthy | Pass Yards | under | 0.20544018948103482 | 2026-12-08T10:51:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920166 | prizepicks | Jordan Love | Pass Yards | under | 0.1928516291134562 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920149 | prizepicks | Geno Smith | Pass Yards | under | 0.1808895920578959 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18086534 | prizepicks | Fernando Mendoza | Pass+Rush+Rec TDs | under | 0.17996295416515862 | 2026-12-13T00:07:15Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|18037835 | prizepicks | Anthony Gould | Rec Targets | under | 0.17666576061063965 | 2026-12-11T10:18:06Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18004473 | prizepicks | Addison Ostrenga | Rec Yards | over | 0.16387274265154206 | 2026-12-12T05:52:36Z | 2026-12-19T12:00:00.000-05:00 |
| prizepicks|18057175 | prizepicks | Jalen McMillan | Rec Targets | under | 0.15615618879707915 | 2026-12-12T05:52:36Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17933742 | prizepicks | Patrick Mahomes | Pass Attempts | under | 0.15504404182893905 | 2026-12-12T05:52:36Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996318 | prizepicks | Carnell Tate | Rec Targets | under | 0.1530347340771142 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996322 | prizepicks | Xavier Restrepo | Rec Targets | under | 0.1507202014570458 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996280 | prizepicks | David Njoku | Rec Targets | under | 0.13924068254992605 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17996270 | prizepicks | Marvin Harrison Jr. | Rec Targets | under | 0.13342057580127076 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009319 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.12029518766246239 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920953 | prizepicks | Luther Burden III | Rec Yards | under | 0.11896121994784903 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18057171 | prizepicks | Jaylen Wright | Rec Targets | under | 0.11644648788659573 | 2026-12-12T05:52:36Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18086536 | prizepicks | Sam Darnold | Pass+Rush+Rec TDs | under | 0.10798425290260794 | 2026-12-13T00:07:15Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17996251 | prizepicks | Rome Odunze | Rec Targets | under | 0.10273710474646058 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18036630 | prizepicks | Eli Stowers | Rec Targets | under | 0.10253498234648484 | 2026-12-11T10:18:06Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996281 | prizepicks | Ladd McConkey | Rec Targets | under | 0.10052269185303908 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|18089161 | prizepicks | Caleb Douglas | Rec Targets | under | 0.09351571359970012 | 2026-12-13T00:07:15Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18086532 | prizepicks | Joe Milton III | Pass+Rush+Rec TDs | under | 0.08726889413958683 | 2026-12-13T00:07:15Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17947179 | prizepicks | Blake Corum | Rec Targets | under | 0.08527899213139367 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17947181 | prizepicks | Xavier Smith | Rec Targets | under | 0.08477723366635204 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|18098760 | prizepicks | Kyle McCord | Fantasy Score | under | 0.08335478134333751 | 2026-12-13T13:17:33Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18036626 | prizepicks | Zavion Thomas | Rec Targets | under | 0.08296702596073058 | 2026-12-11T10:18:06Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996735 | prizepicks | Tank Dell | Recs | under | 0.07951580127366664 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18086531 | prizepicks | Cam Ward | Pass+Rush+Rec TDs | under | 0.07831662109639248 | 2026-12-13T00:07:15Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17947193 | prizepicks | Rashee Rice | Rec Targets | under | 0.07814340044473567 | 2026-12-08T23:32:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18037836 | prizepicks | Deion Burks | Rec Targets | under | 0.07790670198764726 | 2026-12-11T10:18:06Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920974 | prizepicks | Jameson Williams | Rec Yards | under | 0.07563901981136212 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920955 | prizepicks | Caleb Douglas | Rec Yards | under | 0.07539446420127793 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996321 | prizepicks | Tony Pollard | Rec Targets | under | 0.0740405001674076 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920954 | prizepicks | Rome Odunze | Rec Yards | under | 0.07343595142755543 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920775 | prizepicks | Omarion Hampton | Rush Yards | under | 0.07100204260946685 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17996312 | prizepicks | Bucky Irving | Rec Targets | under | 0.06986835057679064 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18092203 | prizepicks | Martin Landaluce | Aces | under | 0.06713193698466857 | 2026-12-13T00:07:15Z | 2026-12-13T11:05:00.000-05:00 |
| prizepicks|17935552 | prizepicks | Chig Okonkwo | Recs | under | 0.0649145044095828 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17950192 | prizepicks | Jameson Williams | Recs | under | 0.0641837063944587 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996265 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.06224345645532481 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009314 | prizepicks | DJ Moore | Rec Targets | under | 0.057135343039032005 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920972 | prizepicks | Amon-Ra St. Brown | Rec Yards | under | 0.05690977900680971 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996323 | prizepicks | Daniel Bellinger | Rec Targets | under | 0.056693546585927845 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996278 | prizepicks | Brock Bowers | Rec Targets | under | 0.05668504960563958 | 2026-12-10T03:02:49Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17947178 | prizepicks | Mike Evans | Rec Targets | under | 0.056304565036846665 | 2026-12-08T23:32:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|18036625 | prizepicks | Sam Roush | Rec Targets | under | 0.05618225960917944 | 2026-12-11T10:18:06Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920766 | prizepicks | Breece Hall | Rush Yards | under | 0.05350806123080798 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996299 | prizepicks | Breece Hall | Rec Targets | under | 0.05318848476410276 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17971338 | prizepicks | Elic Ayomanor | Recs | under | 0.05307060813585185 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996268 | prizepicks | Jameson Williams | Rec Targets | under | 0.05042947191201297 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996310 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.04944836776203465 | 2026-12-10T03:02:49Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17956762 | prizepicks | Jaxon Smith-Njigba | Recs | under | 0.048240169186960835 | 2026-12-10T19:39:59Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17956744 | prizepicks | Zach Charbonnet | Recs | under | 0.04658615562328716 | 2026-12-10T03:02:49Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17996274 | prizepicks | Tyler Warren | Rec Targets | under | 0.046585818947382784 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17968812 | prizepicks | Derrick Henry | Rush TDs | over | 0.04657571356313539 | 2026-12-12T05:52:36Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18004948 | prizepicks | Zavion Thomas | Recs | under | 0.04583786138815504 | 2026-12-13T13:17:33Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996319 | prizepicks | Elic Ayomanor | Rec Targets | under | 0.0455555331816061 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|18009304 | prizepicks | Christian Watson | Rec Targets | under | 0.0435054019343637 | 2026-12-10T03:02:49Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17996250 | prizepicks | Luther Burden III | Rec Targets | under | 0.042346458130820164 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920136 | prizepicks | Jared Goff | Rush Yards | over | 0.041651522462213486 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17935490 | prizepicks | Austin Ekeler | Recs | under | 0.040210076007611506 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17996255 | prizepicks | Jack Endries | Rec Targets | under | 0.039627061910625816 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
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
| prizepicks|17996301 | prizepicks | Makai Lemon | Rec Targets | under | 0.03143463885419562 | 2026-12-10T03:02:49Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920779 | prizepicks | James Cook III | Rush Yards | under | 0.031105737120982746 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920776 | prizepicks | Ashton Jeanty | Rush Yards | under | 0.03051006427835934 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
