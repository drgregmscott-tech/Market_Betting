# Pipeline Digest -- 2026-12-27T05:31:46Z

## Run summary
- Ingestion: 23799 rows (PrizePicks OK, Underdog OK)
- Estimation: 23799 rows estimated (from 23799 ingested props)
- CLV logging: 16 newly flagged, 0 newly closed, 62 still open (112993 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18388162 | prizepicks | Brock Purdy | Pass Yards | under | 0.279688769629871 | 2026-12-22T11:27:52Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18421420 | prizepicks | Geno Smith | INT | under | 0.21724534010295027 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388166 | prizepicks | Jared Goff | Pass Yards | under | 0.2154696385647451 | 2026-12-22T11:27:52Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18507070 | prizepicks | Zachariah Branch | Rec Targets | under | 0.20363655793031887 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388156 | prizepicks | Geno Smith | Pass Yards | under | 0.19900656764255154 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18507069 | prizepicks | Jahan Dotson | Rec Targets | under | 0.17972113453022553 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18491197 | prizepicks | Jahan Dotson | Recs | under | 0.16175862349027048 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18507081 | prizepicks | Xavier Restrepo | Rec Targets | under | 0.16114399322876938 | 2026-12-27T05:42:30Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18472148 | prizepicks | Ladd McConkey | Rec Targets | under | 0.1532066058492605 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18438458 | prizepicks | Spencer Rattler | Pass TDs | under | 0.1425317477521032 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472147 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.1411696801237321 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18514825 | prizepicks | David Njoku | Rec Targets | under | 0.13776621798583688 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388550 | prizepicks | Ladd McConkey | Rec Yards | under | 0.1350897236254316 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18445307 | prizepicks | Ladd McConkey | Recs | under | 0.12489101698896676 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18514828 | prizepicks | Calvin Ridley | Rec Targets | under | 0.11763261777970224 | 2026-12-27T05:42:30Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18519553 | prizepicks | Matz Sels | Goalie Saves | under | 0.11174055925095516 | 2026-12-27T05:42:30Z | 2026-12-27T11:30:00.000-05:00 |
| prizepicks|18419546 | prizepicks | George Kittle | Recs | under | 0.1069565384201756 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18447315 | prizepicks | London Humphreys | Recs | over | 0.10666526240833096 | 2026-12-24T00:22:20Z | 2027-01-01T16:00:00.000-05:00 |
| prizepicks|18388412 | prizepicks | Omarion Hampton | Rush Yards | under | 0.10452289949166182 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423873 | prizepicks | Zay Flowers | Rec Targets | under | 0.09971964006844436 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472139 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.09681551660738463 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18473089 | prizepicks | Cam Ward | Pass TDs | under | 0.09540411987849162 | 2026-12-25T05:55:30Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18479065 | prizepicks | Ted Hurst III | Rec Targets | under | 0.09397615612494292 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18507077 | prizepicks | Jordan Watkins | Rec Targets | under | 0.08872725192452269 | 2026-12-27T05:42:30Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18471273 | prizepicks | Jared Goff | Pass TDs | under | 0.0857349621297826 | 2026-12-24T00:22:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18507073 | prizepicks | Tommy Tremble | Rec Targets | under | 0.08547190312877906 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18514829 | prizepicks | Gunnar Helm | Rec Targets | under | 0.08487194747067517 | 2026-12-27T05:42:30Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18514826 | prizepicks | Quentin Johnston | Rec Targets | under | 0.07788337940246515 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18497870 | prizepicks | Brian Robinson Jr. | Fantasy Score | under | 0.07771013321426345 | 2026-12-26T05:48:18Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18507071 | prizepicks | Elijah Sarratt | Rec Targets | under | 0.07386646563433774 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18419741 | prizepicks | Travis Kelce | Recs | under | 0.07317818211556626 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18472144 | prizepicks | Brock Bowers | Rec Targets | under | 0.07219860323435201 | 2026-12-24T18:50:20Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18471269 | prizepicks | Shedeur Sanders | Pass TDs | under | 0.0721863729598381 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423890 | prizepicks | Noah Gray | Rec Targets | under | 0.0714812042231836 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18471271 | prizepicks | Malik Willis | Pass TDs | under | 0.06797451067835802 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423892 | prizepicks | Travis Kelce | Rec Targets | under | 0.0660350359317523 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18479057 | prizepicks | Brevyn Spann-Ford | Rec Targets | under | 0.06578615931394505 | 2026-12-24T18:50:20Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18514830 | prizepicks | Daniel Bellinger | Rec Targets | under | 0.06420087733903435 | 2026-12-27T05:42:30Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18479064 | prizepicks | Jalen McMillan | Rec Targets | under | 0.06258300741566025 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472158 | prizepicks | Hunter Henry | Rec Targets | under | 0.06038090458374146 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18402215 | prizepicks | Harrison Wallace III | Recs | under | 0.05730749451907191 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472152 | prizepicks | Chris Bell | Rec Targets | under | 0.056616497985610414 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18393783 | prizepicks | Bryce Young | INT | under | 0.05458815611500101 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18507079 | prizepicks | Demarcus Robinson | Rec Targets | under | 0.05397133723513403 | 2026-12-27T05:42:30Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18479060 | prizepicks | Josh Williams | Rec Targets | under | 0.05192575186882009 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472149 | prizepicks | Omarion Hampton | Rec Targets | under | 0.05153427682114187 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388417 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.051343740786006786 | 2026-12-22T11:27:52Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18389752 | prizepicks | Chris Bell | Recs | under | 0.04921341944580371 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423905 | prizepicks | Jahmyr Gibbs | Rec Targets | under | 0.048656297121448144 | 2026-12-24T00:22:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18472160 | prizepicks | Mack Hollins | Rec Targets | under | 0.0454265783910377 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18421476 | prizepicks | Mason Taylor | Recs | under | 0.0438702205157131 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423879 | prizepicks | KC Concepcion Jr. | Rec Targets | under | 0.043379653017815545 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472151 | prizepicks | Caleb Douglas | Rec Targets | under | 0.041952683744183816 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472174 | prizepicks | Kenyon Sadiq | Rec Targets | under | 0.03993824823889336 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18479056 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.03990331301070893 | 2026-12-24T18:50:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18479067 | prizepicks | Tony Pollard | Rec Targets | under | 0.036408540424302305 | 2026-12-24T18:50:20Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18507074 | prizepicks | Mitchell Evans | Rec Targets | under | 0.036072826298996 | 2026-12-27T05:42:30Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472141 | prizepicks | Simi Fehoko | Rec Targets | under | 0.035812757147317464 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18421481 | prizepicks | Garrett Wilson | Recs | under | 0.03524820212188895 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18461665 | prizepicks | Brevyn Spann-Ford | Recs | under | 0.033711532403429056 | 2026-12-25T05:55:30Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18401807 | prizepicks | George Pickens | Recs | under | 0.03215445718218446 | 2026-12-27T05:42:30Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18471272 | prizepicks | Tommy DeVito | Pass TDs | under | 0.030963566128152764 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
