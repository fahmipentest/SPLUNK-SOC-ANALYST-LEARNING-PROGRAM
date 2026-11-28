# 16 — ADVANCED REGEX AND REX

Named extraction:
```spl
| makeresults
| eval _raw="2026-02-10T09:30:00Z user=alice src=192.0.2.25 method=POST uri=/login status=401"
| rex field=_raw "user=(?<username>\S+)\s+src=(?<src_ip>\d{1,3}(?:\.\d{1,3}){3})\s+method=(?<http_method>\S+)\s+uri=(?<uri>\S+)\s+status=(?<status>\d{3})"
| table username src_ip http_method uri status
```

Email-like string:
```spl
| rex field=_raw "(?<email>[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})"
```
SHA-256-like string:
```spl
| rex field=_raw "(?<sha256>\b[a-fA-F0-9]{64}\b)"
```

`rex` extracts; `regex` filters:
```spl
index=web
| regex uri="(?i)\.php($|\?)"
```

Greedy `.*` vs non-greedy `.*?`; use specific patterns. `rex mode=sed` supports substitutions; test on small samples. Configured search-time extractions can use knowledge objects and `props.conf`/`transforms.conf`. An extraction regex does not prove the value is valid or malicious.

Exercises: extract username/IP/status/hash; compare rex and regex; discuss validation.
