[07-STATISTICAL-ANALYSIS.md](https://github.com/user-attachments/files/35550874/07-STATISTICAL-ANALYSIS.md)
# 07 — STATISTICAL ANALYSIS

`stats` transforms events into aggregate rows.

```spl
| makeresults count=8
| streamstats count AS id
| eval src_ip=if(id<=5,"10.10.10.5","10.10.10.8")
| eval action=if(id=2 OR id=4 OR id=7,"failed","success")
| stats count AS total
        count(eval(action="failed")) AS failed
        count(eval(action="success")) AS successful
        by src_ip
| sort - failed
```

Functions:
- `count`: number of events.
- `sum(field)`, `avg(field)`, `min(field)`, `max(field)`.
- `values(field)`: distinct values as multivalue.
- `dc(field)`: distinct count.

SOC interpretation: many failures from one IP can be brute force, but can also result from user error, misconfigured services, password rotation, scanning, or shared NAT/proxy. A threshold is a triage signal, not a verdict.

Exercises: count by host; count distinct usernames by IP; compare total and failed events; give two benign explanations for high failure counts.
