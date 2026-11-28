# 15 — ADVANCED EVAL

Conditional functions:
- `if(condition,true,false)`
- `case(condition,value,...)` — first true condition wins.
- `coalesce(a,b,...)` — first non-NULL value.
- `nullif(a,b)`, `match(field,regex)`, `like(field,pattern)`.

```spl
| makeresults count=5
| streamstats count AS id
| eval username=case(id=1,"alice",id=2,"bob",id=3,"alice",id=4,"carol",true(),"bob")
| eval action=if(id=2 OR id=5,"failed","success")
| eval risk=case(action="failed" AND username="bob","review",action="failed","medium",true(),"normal")
| table id username action risk
```

Multivalue functions: `mvappend`, `mvcount`, `mvindex` (zero-based), `mvjoin`, `split`, `mvexpand`.

```spl
| makeresults
| eval iocs="192.0.2.10,198.51.100.5,203.0.113.8"
| eval ioc_list=split(iocs,",")
| eval ioc_count=mvcount(ioc_list)
| mvexpand ioc_list
| table ioc_list ioc_count
```
`mvexpand` creates separate result rows; it does not create indexed events. Risk labels are triage classifications, not verdicts.

Exercises: create case labels; normalize NULLs; split and expand IOC values.
