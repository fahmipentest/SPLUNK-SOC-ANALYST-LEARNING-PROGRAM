# 14 — SUBSEARCH

A subsearch is nested in square brackets and can return values used by the outer search.

```spl
| makeresults count=5
| streamstats count AS id
| eval source_ip=case(id=1,"10.10.10.5",id=2,"10.10.10.8",id=3,"10.10.10.9",id=4,"10.10.10.15",true(),"10.10.10.20")
| search source_ip=[
    | makeresults count=2
    | eval source_ip=mvappend("10.10.10.5","10.10.10.15")
    | mvexpand source_ip
    | return $source_ip
  ]
| table source_ip
```

The inner search creates IOC values; `return` controls values returned to the outer search. `format` can turn rows into a search expression.

Subsearch execution/result limits apply. Large IOC lists are often better handled with lookups. Validate the inner result rather than assuming all values were returned.

Exercises: add IOCs; explain inner vs outer search; compare subsearch and lookup.
