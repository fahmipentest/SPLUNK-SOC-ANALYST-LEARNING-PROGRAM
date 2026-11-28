# 17 — TIME-BASED ANALYSIS AND ANOMALY DETECTION

Verify timestamp parsing, timezone, ingestion delay, and comparable periods before anomaly analysis.

After-hours example (illustrative business window 08:00–17:00):
```spl
index=auth earliest=-7d latest=now
| eval hour=tonumber(strftime(_time,"%H"))
| eval period=if(hour<8 OR hour>=17,"After Hours","Business Hours")
| stats count by period user
```
After-hours activity is not automatically malicious.

Failed-login trend:
```spl
index=auth earliest=-7d latest=now action=failed
| timechart span=1h count
```

Illustrative z-score:
```spl
index=auth earliest=-7d latest=now action=failed
| bin _time span=1h
| stats count AS events by _time
| eventstats avg(events) AS avg_events stdev(events) AS sd_events
| eval z_score=if(sd_events>0,(events-avg_events)/sd_events,0)
| where z_score>2
| table _time events avg_events sd_events z_score
```
A threshold >2 is not universal. Seasonality, missing zero buckets, small samples, and changing workloads can distort baselines.

Brute-force triage:
```spl
index=auth earliest=-24h latest=now action=failed
| bin _time span=5m
| stats count AS failures by _time src_ip username
| where failures>=5
```
Five failures is illustrative only.

Exercises: chart failures; identify after-hours events; explain shift/weekend/maintenance baselines.
