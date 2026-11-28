[04-SEARCH-AND-FILTERING.md](https://github.com/user-attachments/files/35550825/04-SEARCH-AND-FILTERING.md)
# 04 — SEARCH AND FILTERING

Start narrow: specify the index, time range, and meaningful filters. Avoid broad `index=*` searches over long periods unless justified.

```spl
index=_internal earliest=-24h latest=now
| search log_level=ERROR
| table _time component log_level message
| sort - _time
```

`search` is convenient for field/value filtering:
```spl
index=security
| search action=failed
```

`where` evaluates expressions:
```spl
index=security
| where like(user,"%admin%")
```

Boolean example:
```spl
index=security (action=failed OR action=denied)
| search src_ip=*
```
Use parentheses to make intent clear. Inspect actual field availability before relying on a field.

Synthetic SOC example:
```spl
| makeresults count=6
| streamstats count AS id
| eval src_ip=if(id<=3,"10.10.10.5",if(id<=5,"10.10.10.8","10.10.10.9"))
| eval action=if(id=2 OR id=3 OR id=5,"failed","success")
| search action=failed
| stats count AS failed_attempts by src_ip
| sort - failed_attempts
```
This is demonstration data, not actual authentication evidence.

Exercises: filter one user; filter failed/denied; use `where`; compare time ranges and explain why empty results need validation.
