# 09 — EVENTSTATS AND STREAMSTATS

`stats` transforms events into aggregate rows. `eventstats` calculates aggregates and adds them to each event, preserving event-level rows. `streamstats` calculates running statistics in processing order.

```spl
| makeresults count=6
| streamstats count AS id
| eval src_ip=if(id<=4,"10.10.10.5","10.10.10.8")
| eval action=if(id=2 OR id=3 OR id=5,"failed","success")
| eventstats count(eval(action="failed")) AS total_failed BY src_ip
| table id src_ip action total_failed
```

Running count:
```spl
| makeresults count=5
| streamstats count AS id
| eval action=if(id<=3,"failed","success")
| streamstats count(eval(action="failed")) AS running_failed
| table id action running_failed
```

For chronological investigation:
```spl
index=security
| sort 0 _time
| streamstats count(eval(action="failed")) AS running_failed BY username src_ip
```
Sorting a large dataset can be expensive. A brute-force threshold such as five failures is a lead, not proof.

Exercises: compare row count from `stats` and `eventstats`; calculate running failures; explain why chronological sorting matters.
