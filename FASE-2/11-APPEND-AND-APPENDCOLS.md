# 11 — APPEND AND APPENDCOLS

`append` adds subsearch rows vertically:
```spl
index=security action=failed
| stats count AS event_count by src_ip
| eval category="failed"
| append [
    search index=security action=success
    | stats count AS event_count by src_ip
    | eval category="success"
  ]
| table src_ip category event_count
```

`appendcols` adds fields horizontally by row position, **not by key**. The two result sets must have compatible ordering and row counts or values may be paired incorrectly.

Often better:
```spl
index=security
| stats count(eval(action="failed")) AS failed
        count(eval(action="success")) AS successful
        by src_ip
```

Subsearch limits apply. Exercises: append two categories; compare with conditional stats; explain why appendcols can misalign records.
