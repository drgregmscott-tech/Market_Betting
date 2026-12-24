# Pipeline Digest -- 2026-12-24T18:41:37Z

## Run summary
- Ingestion: 38416 rows (PrizePicks OK, Underdog OK)
- Estimation: 38416 rows estimated (from 38416 ingested props)
- CLV logging: 24 newly flagged, 0 newly closed, 85 still open (112968 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|18423449 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18388162 | prizepicks | Brock Purdy | Pass Yards | under | 0.279688769629871 | 2026-12-22T11:27:52Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18471675 | prizepicks | Tank Bigsby | Rec Targets | under | 0.25200897784084064 | 2026-12-24T00:22:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18388164 | prizepicks | Dak Prescott | Pass Yards | under | 0.24545513418421694 | 2026-12-22T11:27:52Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18421420 | prizepicks | Geno Smith | INT | under | 0.21724534010295027 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388166 | prizepicks | Jared Goff | Pass Yards | under | 0.2154696385647451 | 2026-12-22T11:27:52Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18423439 | prizepicks | Jonathan Taylor | Rec Targets | under | 0.20803616345737297 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18467645 | prizepicks | Tank Bigsby | Recs | under | 0.2002537432928796 | 2026-12-24T00:22:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18388156 | prizepicks | Geno Smith | Pass Yards | under | 0.19900656764255154 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18466976 | prizepicks | Anthony Richardson Sr. | Pass+Rush+Rec TDs | under | 0.1985395047287023 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18388154 | prizepicks | Kirk Cousins | Pass Yards | under | 0.19609399077275502 | 2026-12-22T11:27:52Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18479244 | prizepicks | Josh Jacobs | Rush TDs | under | 0.18820527421826527 | 2026-12-24T18:50:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18479243 | prizepicks | James Cook III | Rush TDs | over | 0.1837257680548693 | 2026-12-24T18:50:20Z | 2026-12-25T16:30:00.000-05:00 |
| prizepicks|18472148 | prizepicks | Ladd McConkey | Rec Targets | under | 0.1532066058492605 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18471671 | prizepicks | Konata Mumpfield | Rec Targets | under | 0.1485397048055791 | 2026-12-24T00:22:20Z | 2026-12-25T20:15:00.000-05:00 |
| prizepicks|18438458 | prizepicks | Spencer Rattler | Pass TDs | under | 0.1425317477521032 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472147 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.1411696801237321 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423260 | prizepicks | Rome Odunze | Rec Targets | under | 0.1410902573143481 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18388550 | prizepicks | Ladd McConkey | Rec Yards | under | 0.1350897236254316 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423448 | prizepicks | Jordan Addison | Rec Targets | under | 0.12628648520216068 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18445307 | prizepicks | Ladd McConkey | Recs | under | 0.12489101698896676 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18479541 | prizepicks | Emanuel Wilson | Rec Targets | under | 0.12488123808445717 | 2026-12-24T18:50:20Z | 2026-12-25T20:15:00.000-05:00 |
| prizepicks|18422666 | prizepicks | Jonnu Smith | Rec Targets | under | 0.12230637330868777 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18479590 | prizepicks | Sean Tucker | Fantasy Score | under | 0.12023549798174482 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388554 | prizepicks | Trey McBride | Rec Yards | under | 0.1164467614395257 | 2026-12-22T11:27:52Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423895 | prizepicks | Mike Evans | Rec Targets | under | 0.11566165352682589 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18419546 | prizepicks | George Kittle | Recs | under | 0.1069565384201756 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18447315 | prizepicks | London Humphreys | Recs | over | 0.10666526240833096 | 2026-12-24T00:22:20Z | 2027-01-01T16:00:00.000-05:00 |
| prizepicks|18423437 | prizepicks | Anthony Gould | Rec Targets | under | 0.103187871021312 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18423873 | prizepicks | Zay Flowers | Rec Targets | under | 0.09971964006844436 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472139 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.09681551660738463 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18359186 | prizepicks | Tanner McKee | Pass Attempts | under | 0.09547578169820636 | 2026-12-24T18:50:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18479065 | prizepicks | Ted Hurst III | Rec Targets | under | 0.09397615612494292 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423265 | prizepicks | Khalil Shakir | Rec Targets | under | 0.09342539395676852 | 2026-12-24T00:22:20Z | 2026-12-25T16:30:00.000-05:00 |
| prizepicks|18471273 | prizepicks | Jared Goff | Pass TDs | under | 0.0857349621297826 | 2026-12-24T00:22:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18419741 | prizepicks | Travis Kelce | Recs | under | 0.07317818211556626 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18392288 | prizepicks | Jonathan Taylor | Recs | under | 0.0725641084330595 | 2026-12-24T11:30:28Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18472144 | prizepicks | Brock Bowers | Rec Targets | under | 0.07219860323435201 | 2026-12-24T18:50:20Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18471269 | prizepicks | Shedeur Sanders | Pass TDs | under | 0.0721863729598381 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423890 | prizepicks | Noah Gray | Rec Targets | under | 0.0714812042231836 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18471271 | prizepicks | Malik Willis | Pass TDs | under | 0.06797451067835802 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423892 | prizepicks | Travis Kelce | Rec Targets | under | 0.0660350359317523 | 2026-12-24T00:22:20Z | 2026-12-27T16:25:00.000-05:00 |
| prizepicks|18479057 | prizepicks | Brevyn Spann-Ford | Rec Targets | under | 0.06578615931394505 | 2026-12-24T18:50:20Z | 2026-12-27T20:20:00.000-05:00 |
| prizepicks|18423263 | prizepicks | DJ Moore | Rec Targets | under | 0.06538309919496554 | 2026-12-24T00:22:20Z | 2026-12-25T16:30:00.000-05:00 |
| prizepicks|18479064 | prizepicks | Jalen McMillan | Rec Targets | under | 0.06258300741566025 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18358679 | prizepicks | Rome Odunze | Recs | under | 0.06239836750024186 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18472158 | prizepicks | Hunter Henry | Rec Targets | under | 0.06038090458374146 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18471666 | prizepicks | Colby Parkinson | Rec Targets | under | 0.058502195092362985 | 2026-12-24T00:22:20Z | 2026-12-25T20:15:00.000-05:00 |
| prizepicks|18423440 | prizepicks | Laquon Treadwell | Rec Targets | under | 0.058501654251719604 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18402215 | prizepicks | Harrison Wallace III | Recs | under | 0.05730749451907191 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472152 | prizepicks | Chris Bell | Rec Targets | under | 0.056616497985610414 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18422660 | prizepicks | Marvin Harrison Jr. | Rec Targets | under | 0.055972370584022935 | 2026-12-24T00:22:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18471669 | prizepicks | Max Klare | Rec Targets | under | 0.05491169118230943 | 2026-12-24T00:22:20Z | 2026-12-25T20:15:00.000-05:00 |
| prizepicks|18393783 | prizepicks | Bryce Young | INT | under | 0.05458815611500101 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18471267 | prizepicks | Anthony Richardson Sr. | Pass TDs | under | 0.054481952774833475 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18423283 | prizepicks | Jack Endries | Rec Targets | under | 0.05373295526382771 | 2026-12-24T00:22:20Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18386447 | prizepicks | Colby Parkinson | Recs | under | 0.052627543100927654 | 2026-12-24T11:30:28Z | 2026-12-25T20:15:00.000-05:00 |
| prizepicks|18423450 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.052455155539522624 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18479060 | prizepicks | Josh Williams | Rec Targets | under | 0.05192575186882009 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472149 | prizepicks | Omarion Hampton | Rec Targets | under | 0.05153427682114187 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18389752 | prizepicks | Chris Bell | Recs | under | 0.04921341944580371 | 2026-12-24T11:30:28Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423905 | prizepicks | Jahmyr Gibbs | Rec Targets | under | 0.048656297121448144 | 2026-12-24T00:22:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18423442 | prizepicks | Antonio Williams | Rec Targets | under | 0.047926088911377396 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18465624 | prizepicks | Bernd Leno | Goalie Saves | under | 0.047577399967945966 | 2026-12-24T00:22:20Z | 2026-12-26T10:00:00.000-05:00 |
| prizepicks|18422668 | prizepicks | Josh Jacobs | Rec Targets | under | 0.04717055284095839 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18378559 | prizepicks | Christian Watson | Recs | under | 0.047041857996508285 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18472160 | prizepicks | Mack Hollins | Rec Targets | under | 0.0454265783910377 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18421476 | prizepicks | Mason Taylor | Recs | under | 0.0438702205157131 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423879 | prizepicks | KC Concepcion Jr. | Rec Targets | under | 0.043379653017815545 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18472151 | prizepicks | Caleb Douglas | Rec Targets | under | 0.041952683744183816 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423876 | prizepicks | Tetairoa McMillan | Rec Targets | under | 0.040978527319537994 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18388539 | prizepicks | Ja'Marr Chase | Rec Yards | under | 0.04044024795137757 | 2026-12-22T11:27:52Z | 2026-12-26T16:30:00.000-05:00 |
| prizepicks|18472174 | prizepicks | Kenyon Sadiq | Rec Targets | under | 0.03993824823889336 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18479056 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.03990331301070893 | 2026-12-24T18:50:20Z | 2026-12-28T20:15:00.000-05:00 |
| prizepicks|18422667 | prizepicks | Matthew Golden | Rec Targets | under | 0.0376150908655537 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18423259 | prizepicks | Luther Burden III | Rec Targets | under | 0.03722100685473728 | 2026-12-24T00:22:20Z | 2026-12-25T13:00:00.000-05:00 |
| prizepicks|18479067 | prizepicks | Tony Pollard | Rec Targets | under | 0.036408540424302305 | 2026-12-24T18:50:20Z | 2026-12-27T16:05:00.000-05:00 |
| prizepicks|18423445 | prizepicks | Stefon Diggs | Rec Targets | under | 0.0358514314318773 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18472141 | prizepicks | Simi Fehoko | Rec Targets | under | 0.035812757147317464 | 2026-12-24T18:50:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18421481 | prizepicks | Garrett Wilson | Recs | under | 0.03524820212188895 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18461481 | prizepicks | Makai Lemon | Rec Targets | under | 0.03380742038631557 | 2026-12-24T00:22:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18388545 | prizepicks | T.J. Hockenson | Rec Yards | under | 0.03263343286904119 | 2026-12-22T11:27:52Z | 2026-12-26T20:00:00.000-05:00 |
| prizepicks|18359201 | prizepicks | Xavier Hutchinson | Recs | under | 0.031761710732891135 | 2026-12-24T18:50:20Z | 2026-12-24T20:15:00.000-05:00 |
| prizepicks|18471272 | prizepicks | Tommy DeVito | Pass TDs | under | 0.030963566128152764 | 2026-12-24T00:22:20Z | 2026-12-27T13:00:00.000-05:00 |
| prizepicks|18423443 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.030364717029640942 | 2026-12-24T00:22:20Z | 2026-12-26T20:00:00.000-05:00 |
