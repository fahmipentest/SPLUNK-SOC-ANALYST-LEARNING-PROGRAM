# 20 — ADVANCED SOC INVESTIGATION AND EVENT CORRELATION

Useful correlation fields: `_time`, `host`, `user`, `src_ip`, `dest_ip`, `process_id`, `parent_process_id`, `process_name`, `action`. Normalize carefully; identical names must have identical semantics.

Failed then success:
```spl
index=auth earliest=-24h latest=now
| sort 0 _time
| streamstats count(eval(action="failed")) AS failed_count current=f BY username src_ip
| where action="success" AND failed_count>0
| table _time username src_ip action failed_count host
```
This is simplified. Validate ordering, reset behavior, and time-window semantics before production use.

`eventstats` can count all events in a group, including events that happen after a success. It does not by itself prove failures preceded the success. Use chronological logic.

Process/network correlation can use host, user, and PID, but PIDs can be reused; telemetry may be delayed or incomplete. Add process start time, parent process, command line, and host context.

A document application spawning PowerShell can be suspicious, but validate signer, path, command line, user activity, child behavior, and network evidence.

Incident timeline should record timestamp/timezone, source, host/user, action/outcome, source/destination, process, evidence reference, and analyst interpretation.

Report: summary; hypothesis; scope; sources/limitations; timeline; evidence/SPL; alternative explanations; impact; conclusion/confidence; recommendations. Synthetic or historical data is not proof of a real compromise.

Exercises: build failed-to-success search; explain `current=f`; list PID correlation risks; write a short timeline.
