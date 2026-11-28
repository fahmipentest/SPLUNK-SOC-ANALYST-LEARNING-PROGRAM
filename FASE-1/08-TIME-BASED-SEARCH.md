[08-TIME-BASED-SEARCH.md](https://github.com/user-attachments/files/35550889/08-TIME-BASED-SEARCH.md)
# 08 — TIME-BASED SEARCH

`_time` is Splunk's interpreted event timestamp. Verify parsing, time zone, and range before drawing conclusions.

Common ranges: `earliest=-15m latest=now`, `-1h`, `-24h`, `-7d`, `-30d`. `@d` snaps to a time boundary; `earliest=-1d@d` is a calendar-boundary expression, not simply a rolling 24 hours.

Functions:
- `now()` current epoch.
- `strftime(epoch,"%Y-%m-%d %H:%M:%S")` epoch to readable text.
- `strptime(text,"%Y-%m-%d %H:%M:%S")` text to epoch.
- `relative_time()` computes relative epoch time.

```spl
| makeresults
| eval current_epoch=now()
| eval readable_time=strftime(current_epoch,"%Y-%m-%d %H:%M:%S")
| table current_epoch readable_time
```

Trend:
```spl
index=security earliest=-24h latest=now
| timechart span=1h count by action
```

Buckets:
```spl
index=security earliest=-24h latest=now
| bin _time span=5m
| stats count by _time src_ip
```

Exercises: compare last hour/day; chart failures; distinguish rolling 24h from previous calendar day; explain time-zone impact.
