# 12 — JOIN

`join` combines a main search and subsearch by key:
- `type=inner`: only matched rows.
- `type=left`: retains main/left rows.
- `max`: controls matches per main row; `max=0` allows unlimited matches but can be costly.

```spl
index=auth
| rename source_ip AS src_ip
| join type=left src_ip [
    search index=threat_intel
    | rename indicator AS src_ip
    | fields src_ip reputation threat_type
  ]
| table _time user src_ip action reputation threat_type
```

Confirm both keys mean the same thing. Duplicate keys can create unexpected matches. Subsearch limits vary by settings/version; check documentation for exact values. `join` can be expensive; consider `lookup`, `stats`, or `eventstats`.

A `Clean` TI label does not guarantee safety; an unmatched indicator is not proof of benign activity.

Exercises: compare inner/left; investigate unmatched IPs; compare join with lookup.
