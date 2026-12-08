# Pipeline Digest -- 2026-12-08T10:50:41Z

## Run summary
- Ingestion: 34844 rows (PrizePicks OK, Underdog OK)
- Estimation: 34844 rows estimated (from 34844 ingested props)
- CLV logging: 52 newly flagged, 0 newly closed, 52 still open (112669 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17923009 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920160 | prizepicks | Justin Herbert | Pass Yards | under | 0.35094246505677495 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920147 | prizepicks | Caleb Williams | Pass Yards | under | 0.33610759654776323 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920161 | prizepicks | Fernando Mendoza | Pass Yards | under | 0.32151158591491935 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920156 | prizepicks | Cam Ward | Pass Yards | under | 0.3074498814254364 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920151 | prizepicks | Anthony Richardson Sr. | Pass Yards | under | 0.2989976602514559 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920152 | prizepicks | Joe Milton III | Pass Yards | under | 0.2856961515724393 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920148 | prizepicks | Bo Nix | Pass Yards | under | 0.276270936210948 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920157 | prizepicks | Jared Goff | Pass Yards | under | 0.2718777295038902 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920165 | prizepicks | Josh Allen | Pass Yards | under | 0.2553547802756564 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920153 | prizepicks | Bryce Young | Pass Yards | under | 0.2515967812887039 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920167 | prizepicks | Mason Rudolph | Pass Yards | under | 0.2514715799219901 | 2026-12-08T10:51:50Z | 2026-12-14T20:15:00.000-05:00 |
| prizepicks|17920155 | prizepicks | Jacoby Brissett | Pass Yards | under | 0.22761869965011228 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920164 | prizepicks | J.J. McCarthy | Pass Yards | under | 0.20544018948103482 | 2026-12-08T10:51:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920168 | prizepicks | Trevor Lawrence | Pass Yards | under | 0.20381117735094012 | 2026-12-08T10:51:50Z | 2026-12-14T20:15:00.000-05:00 |
| prizepicks|17920154 | prizepicks | Baker Mayfield | Pass Yards | under | 0.1994586173030638 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920166 | prizepicks | Jordan Love | Pass Yards | under | 0.1928516291134562 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920149 | prizepicks | Geno Smith | Pass Yards | under | 0.1808895920578959 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920159 | prizepicks | Joe Burrow | Pass Yards | under | 0.16983290021505926 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920780 | prizepicks | Josh Jacobs | Rush Yards | under | 0.1485311054462033 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17923013 | prizepicks | Hunter Henry | Rec Targets | under | 0.1440933250478329 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920968 | prizepicks | Emeka Egbuka | Rec Yards | under | 0.12378251512808192 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920959 | prizepicks | Stefon Diggs | Rec Yards | under | 0.12360054119324915 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920953 | prizepicks | Luther Burden III | Rec Yards | under | 0.11896121994784903 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920765 | prizepicks | Jonah Coleman | Rush Yards | under | 0.11438898530319175 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920140 | prizepicks | Fernando Mendoza | Rush Yards | under | 0.11366740510954643 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920778 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.08713329254306801 | 2026-12-08T10:51:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920958 | prizepicks | Nico Collins | Rec Yards | under | 0.08257774720811761 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920762 | prizepicks | Quinshon Judkins | Rush Yards | under | 0.08151446984433175 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920991 | prizepicks | Tucker Kraft | Rec Yards | under | 0.07789752726301713 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920974 | prizepicks | Jameson Williams | Rec Yards | under | 0.07563901981136212 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920955 | prizepicks | Caleb Douglas | Rec Yards | under | 0.07539446420127793 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920954 | prizepicks | Rome Odunze | Rec Yards | under | 0.07343595142755543 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17923010 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.071351384069258 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920775 | prizepicks | Omarion Hampton | Rush Yards | under | 0.07100204260946685 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
| prizepicks|17920987 | prizepicks | DJ Moore | Rec Yards | under | 0.06757742894414098 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920786 | prizepicks | Bucky Irving | Rec Yards | under | 0.0584068957197974 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920972 | prizepicks | Amon-Ra St. Brown | Rec Yards | under | 0.05690977900680971 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920767 | prizepicks | Jacory Croskey-Merritt | Rush Yards | under | 0.05582170728534275 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920982 | prizepicks | Mike Evans | Rec Yards | under | 0.054073050897325836 | 2026-12-08T10:51:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920766 | prizepicks | Breece Hall | Rush Yards | under | 0.05350806123080798 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920960 | prizepicks | Tyler Warren | Rec Yards | under | 0.04777655827691052 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920769 | prizepicks | Saquon Barkley | Rush Yards | under | 0.046091021096526075 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920969 | prizepicks | Zay Flowers | Rec Yards | under | 0.04603171871006018 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920981 | prizepicks | George Kittle | Rec Yards | under | 0.04321839224701962 | 2026-12-08T10:51:50Z | 2026-12-13T16:25:00.000-05:00 |
| prizepicks|17920136 | prizepicks | Jared Goff | Rush Yards | over | 0.041651522462213486 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17923016 | prizepicks | Romeo Doubs | Rec Targets | under | 0.03937850302549195 | 2026-12-08T10:51:50Z | 2026-12-10T20:15:00.000-05:00 |
| prizepicks|17920977 | prizepicks | Ja'Marr Chase | Rec Yards | under | 0.03854183388596377 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920768 | prizepicks | Jonathan Taylor | Rush Yards | under | 0.037832783021604754 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920134 | prizepicks | Jacoby Brissett | Rush Yards | over | 0.03166456914628313 | 2026-12-08T10:51:50Z | 2026-12-13T13:00:00.000-05:00 |
| prizepicks|17920779 | prizepicks | James Cook III | Rush Yards | under | 0.031105737120982746 | 2026-12-08T10:51:50Z | 2026-12-13T20:20:00.000-05:00 |
| prizepicks|17920776 | prizepicks | Ashton Jeanty | Rush Yards | under | 0.03051006427835934 | 2026-12-08T10:51:50Z | 2026-12-13T16:05:00.000-05:00 |
