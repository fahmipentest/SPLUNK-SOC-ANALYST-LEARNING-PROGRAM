# 06 — REGEX AND FIELD EXTRACTION

Regex describes text patterns. `rex` extracts fields; `regex` filters events.

Common tokens: `.` any character; `\d` digit; `\w` word; `\s` whitespace; `+` one or more; `*` zero or more; `?` optional/non-greedy modifier; `{n}` exact repetitions; `^` start; `$` end; `[]` character class; `()` group; `|` alternation; `\.` literal dot.

Extract IP:
```spl
| makeresults
| eval _raw="2026-01-01 src=192.0.2.25 action=blocked user=alice"
| rex field=_raw "src=(?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| table src_ip
```
The named capture `(?<src_ip>...)` creates a field. This pattern is an extraction convenience, not a strict IPv4 validator; invalid octets may match.

Filter:
```spl
index=security
| regex user="^svc_.*"
```

Greedy `.*` consumes as much as possible; non-greedy `.*?` tries to consume as little as possible while allowing the rest of the expression to match. Specific patterns are usually safer and faster.

Exercises: extract username, IP, HTTP status; explain `rex` vs `regex`; explain extraction vs validation.
