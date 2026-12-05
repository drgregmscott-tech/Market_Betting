# Pipeline Digest -- 2026-12-05T17:06:11Z

## Run summary
- Ingestion: 49900 rows (PrizePicks OK, Underdog OK)
- Estimation: 49900 rows estimated (from 49900 ingested props)
- CLV logging: 1 newly flagged, 0 newly closed, 65 still open (112610 total ever logged)

## Currently open flags
Sizing is a manual step (sizing_engine.py, Session 2.6) -- this table is what to scan to pick a pair worth sizing.

| flag_id | platform | player_name | stat_type | flagged_side | first_flagged_edge | first_flagged_at | game_start_time |
|---|---|---|---|---|---|---|---|
| prizepicks|17657984 | prizepicks | Justin Jefferson | Rec Yards | under | 0.35094246505677495 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17796500 | prizepicks | Justin Jefferson | Rec Targets | under | 0.35094246505677495 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17656899 | prizepicks | Sam Darnold | Pass Yards | under | 0.26461641921286394 | 2026-12-02T13:55:39Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17661744 | prizepicks | Eddy Pineiro | Kicking Points | under | 0.2578865324737988 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17669541 | prizepicks | Shedeur Sanders | Pass Attempts | under | 0.18278626105703444 | 2026-12-04T20:52:19Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17702263 | prizepicks | Cam Ward | Pass Attempts | under | 0.18136797390385717 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17824003 | prizepicks | Nate Boerkircher | Rec Targets | under | 0.17865168437908852 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17710805 | prizepicks | Jordan Mason | Rush+Rec Yds | under | 0.17341468347755395 | 2026-12-03T18:09:26Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17790720 | prizepicks | Bo Nix | Pass+Rush+Rec TDs | under | 0.16866631931358056 | 2026-12-03T18:09:26Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17825711 | prizepicks | Nate Boerkircher | Recs | under | 0.168398885633121 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657001 | prizepicks | Christian McCaffrey | Rush Yards | under | 0.14452692146395651 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657980 | prizepicks | Trey McBride | Rec Yards | under | 0.1391098088703785 | 2026-12-02T13:55:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17796345 | prizepicks | Kyle Pitts Sr. | Rec Targets | under | 0.13427580743996903 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17823969 | prizepicks | Simi Fehoko | Rec Targets | under | 0.131006973894784 | 2026-12-05T07:35:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17824004 | prizepicks | Travis Hunter | Rec Targets | under | 0.12721439017540392 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17665218 | prizepicks | CJ Miller | Rec Yards | over | 0.12374382810232509 | 2026-12-05T07:35:39Z | 2026-12-05T12:00:00.000-05:00 |
| prizepicks|17823997 | prizepicks | Mike Evans | Rec Targets | under | 0.12255091249417804 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17790724 | prizepicks | Sam Darnold | Pass TDs | under | 0.11470970554343263 | 2026-12-03T18:09:26Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17824002 | prizepicks | Josh Cameron | Rec Targets | under | 0.11412953420107907 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17702743 | prizepicks | Javonte Williams | Rush TDs | over | 0.11139339194748199 | 2026-12-03T18:09:26Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17796362 | prizepicks | Rome Odunze | Rec Targets | under | 0.10900768245432879 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796374 | prizepicks | Jaxon Smith-Njigba | Rec Targets | under | 0.10514523364713191 | 2026-12-04T10:23:02Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17790722 | prizepicks | Shedeur Sanders | Pass TDs | under | 0.1039624427374658 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796361 | prizepicks | Luther Burden III | Rec Targets | under | 0.0991457208248302 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17673850 | prizepicks | Jared Goff | Pass Attempts | under | 0.09796310703162991 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796511 | prizepicks | Malachi Fields | Rec Targets | under | 0.09056626099169174 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17823973 | prizepicks | Ladd McConkey | Rec Targets | under | 0.08287431709571358 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17797425 | prizepicks | Chig Okonkwo | Rec Targets | under | 0.08197781655626979 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17797426 | prizepicks | Stefon Diggs | Rec Targets | under | 0.08142759911190134 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657958 | prizepicks | Chig Okonkwo | Rec Yards | under | 0.08012814443644045 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17797422 | prizepicks | Carnell Tate | Rec Targets | under | 0.07869814766131555 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796434 | prizepicks | Christian Watson | Rec Targets | under | 0.07293486503200797 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796501 | prizepicks | T.J. Hockenson | Rec Targets | under | 0.06584202287701546 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17656867 | prizepicks | Jared Goff | Rush Yards | over | 0.06455813972934032 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17823990 | prizepicks | Amon-Ra St. Brown | Rec Targets | under | 0.06442724654670617 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17790719 | prizepicks | Caleb Williams | Pass+Rush+Rec TDs | under | 0.06246643157136267 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17824001 | prizepicks | Jakobi Meyers | Rec Targets | under | 0.06102561654141414 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17657709 | prizepicks | Arch Manning | Rush Atts | under | 0.05887925882827383 | 2026-12-03T18:09:26Z | 2026-12-05T16:00:00.000-05:00 |
| prizepicks|17656901 | prizepicks | Arch Manning | Pass Comp | under | 0.05756263895427194 | 2026-12-04T10:23:02Z | 2026-12-05T16:00:00.000-05:00 |
| prizepicks|17824005 | prizepicks | Calvin Ridley | Rec Targets | under | 0.056311211971773245 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17791998 | prizepicks | Jonnu Smith | Rec Targets | over | 0.05471602794972552 | 2026-12-03T18:09:26Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796502 | prizepicks | Eli Raridon | Rec Targets | under | 0.05360261091913032 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17796498 | prizepicks | Ollie Gordon II | Rec Targets | under | 0.05096177082768438 | 2026-12-04T10:23:02Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17662979 | prizepicks | Anthony Woods | Rush Atts | over | 0.04778129629222283 | 2026-12-02T13:55:39Z | 2026-12-05T20:00:00.000-05:00 |
| prizepicks|17796503 | prizepicks | Hunter Henry | Rec Targets | under | 0.04741250417177001 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17824007 | prizepicks | Treylon Burks | Rec Targets | under | 0.04741157070190971 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17656997 | prizepicks | Luther Burden III | Rush Yards | over | 0.04649877570979133 | 2026-12-02T13:55:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796373 | prizepicks | Zach Charbonnet | Rec Targets | under | 0.043423008500143356 | 2026-12-04T10:23:02Z | 2026-12-07T20:15:00.000-05:00 |
| prizepicks|17823967 | prizepicks | Harrison Wallace III | Rec Targets | under | 0.041866722411096347 | 2026-12-05T07:35:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17825713 | prizepicks | Austin Ekeler | Recs | under | 0.04081500754277034 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17823986 | prizepicks | Pat Bryant | Rec Targets | under | 0.04069435736990834 | 2026-12-05T07:35:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17825712 | prizepicks | Dylan Sampson | Recs | under | 0.03947922830979089 | 2026-12-05T17:12:37Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17824006 | prizepicks | Elic Ayomanor | Rec Targets | under | 0.03775453596119982 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17707760 | prizepicks | Clint Walker | Rec Yards | over | 0.03773583755034249 | 2026-12-02T13:55:39Z | 2026-12-05T12:00:00.000-05:00 |
| prizepicks|17797424 | prizepicks | Tony Pollard | Rec Targets | under | 0.03736872269425906 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17825719 | prizepicks | Darius Cooper | Recs | under | 0.03651209770956598 | 2026-12-05T07:35:39Z | 2026-12-06T16:05:00.000-05:00 |
| prizepicks|17796346 | prizepicks | Dalton Kincaid | Rec Targets | under | 0.03548922246883246 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17657007 | prizepicks | DJ Moore | Rush Yards | over | 0.033832892766232914 | 2026-12-02T13:55:39Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17823996 | prizepicks | George Kittle | Rec Targets | under | 0.033688162620962414 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796436 | prizepicks | Tucker Kraft | Rec Targets | under | 0.033414720374011386 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796507 | prizepicks | Jordyn Tyson | Rec Targets | under | 0.03265229047592477 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17797417 | prizepicks | Bucky Irving | Rec Targets | under | 0.032247509652616246 | 2026-12-04T10:23:02Z | 2026-12-06T13:00:00.000-05:00 |
| prizepicks|17796348 | prizepicks | DJ Moore | Rec Targets | under | 0.03175099377658719 | 2026-12-04T10:23:02Z | 2026-12-06T16:25:00.000-05:00 |
| prizepicks|17662457 | prizepicks | Josh Hoover | Rush Atts | under | 0.031749451419952224 | 2026-12-03T18:09:26Z | 2026-12-05T20:00:00.000-05:00 |
| prizepicks|17823981 | prizepicks | Jack Endries | Rec Targets | under | 0.030307281867919866 | 2026-12-05T07:35:39Z | 2026-12-06T13:00:00.000-05:00 |
