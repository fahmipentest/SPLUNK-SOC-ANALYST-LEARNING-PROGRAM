# 18 — ADVANCED STATISTICAL ANALYSIS

Functions: `avg`, `stdev`, `median`, `perc95`, `dc`, `values`. Median is more robust to extreme outliers than mean; percentiles describe distribution tails.

Password-spraying hypothesis:
```spl
index=auth earliest=-24h latest=now action=failed
| bin _time span=5m
| stats count AS attempts dc(username) AS distinct_users values(username) AS users by _time src_ip
| where distinct_users>=10
| sort - distinct_users
```
Ten distinct users is an example threshold. Investigate NAT, identity services, source ownership, and subsequent successes.

Port-scan hypothesis:
```spl
index=network earliest=-24h latest=now
| bin _time span=5m
| stats dc(dest_port) AS distinct_ports count AS connections values(dest_port) AS ports by _time src_ip dest_ip
| where distinct_ports>=20
```
A high port count may also be monitoring or legitimate service discovery.

Anomaly score:
```spl
index=auth earliest=-7d latest=now action=failed
| bin _time span=1h
| stats count AS events by _time
| eventstats avg(events) AS avg_events stdev(events) AS sd_events
| eval z_score=if(sd_events>0,(events-avg_events)/sd_events,0)
| sort - z_score
```
This simplified baseline needs careful handling of missing buckets and seasonality.

Exercises: calculate distinct users and ports; compare mean/median/percentile; explain why thresholds do not confirm an incident.
