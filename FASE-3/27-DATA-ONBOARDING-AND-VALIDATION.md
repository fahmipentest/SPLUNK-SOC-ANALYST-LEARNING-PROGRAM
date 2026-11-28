# 27 — DATA ONBOARDING AND VALIDATION

Onboarding depends on package format. Some releases may contain raw data; others may include indexes, apps, or environment-specific content. Follow version-specific official documentation. Do not blindly upload large archives through Splunk Web.

Validation layers:
1. File: archive opens, checksum matches, expected files exist.
2. Ingestion: expected index exists, events searchable, sourcetypes/sources present.
3. Quality: `_time` plausible, host/source sensible, fields extracted.
4. Coverage: counts, time range, known sources, gaps documented.

Index inventory:
```spl
| eventcount summarize=false index=*
```
Dataset distribution:
```spl
index=<verified_index> earliest=0
| stats count by sourcetype source host
| sort - count
```
Time coverage:
```spl
index=<verified_index> earliest=0
| stats min(_time) AS first_event max(_time) AS last_event count
| eval first_event=strftime(first_event,"%Y-%m-%d %H:%M:%S")
| eval last_event=strftime(last_event,"%Y-%m-%d %H:%M:%S")
```
Sample:
```spl
index=<verified_index> earliest=0
| head 20
```

Report dataset version, Splunk version, onboarding method, index, event count, time range, sourcetype distribution, fields, parsing issues, and limitations.
