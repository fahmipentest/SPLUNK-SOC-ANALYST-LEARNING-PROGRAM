[21-DASHBOARD-REPORTING-ALERTS.md](https://github.com/user-attachments/files/35551005/21-DASHBOARD-REPORTING-ALERTS.md)
# 21 — DASHBOARDS, REPORTS, AND ALERT MANAGEMENT

Dashboard panels should answer operational questions:
1. Total authentication events (Single Value).
2. Failed logins (Single Value).
3. Successful logins (Single Value).
4. Failed-login trend (Line).
5. Top source IPs (Bar).
6. Authentication status (Pie/bar).
7. Network activity (Table).
8. Suspicious process monitoring (Table).

Example searches:
```spl
index=auth earliest=-24h latest=now action=failed
| stats count AS failed_logins
```
```spl
index=auth earliest=-24h latest=now
| stats count AS events by src_ip
| sort - events
| head 10
```
```spl
index=auth earliest=-24h latest=now
| timechart span=1h count by action
```

Typical workflow: Search & Reporting → run/validate SPL → Visualization → Save As → Dashboard Panel → create/select dashboard. Labels and dashboard experiences vary by version; Dashboard Studio or Classic may be available.

Reports can be saved and scheduled. `earliest=-24h` is a rolling 24-hour window, not necessarily the previous calendar day.

Alerts need a clear schedule, trigger, severity, owner, notification, and throttling. Avoid duplicate alerts from overlapping windows.

`makeresults` examples are synthetic and should not be represented as live SOC dashboards.

Exercises: create failed-login, top-IP, and timechart panels; explain how to pivot from a panel into raw events.
