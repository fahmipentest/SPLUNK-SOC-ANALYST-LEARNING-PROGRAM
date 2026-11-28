# 19 — SOC DETECTION ENGINEERING

Lifecycle: log source → collection → parsing/normalization → searchable data → detection logic → alert → SOC triage → investigation → escalation/closure → tuning.

IOC = indicator associated with malicious activity; IOA = indicator of attack activity; behavioral detection = pattern-based detection.

Document every rule:
- name/owner/objective/hypothesis;
- source/index/sourcetype/required fields;
- SPL/time window/threshold rationale;
- severity/confidence;
- false positives;
- investigation and escalation steps;
- MITRE ATT&CK mapping if justified;
- tests, evidence, version, tuning history.

Example repeated failed login:
```spl
index=auth earliest=-15m latest=now action=failed
| stats count AS failures values(user) AS users by src_ip
| where failures>=5
| eval detection_name="Repeated Authentication Failures"
| table src_ip failures users detection_name
```
Five failures is only a sample threshold. Correlate with successful logins, identity context, source ownership, and asset criticality.

PowerShell clue:
```spl
index=endpoint earliest=-24h latest=now
| search process_name="powershell.exe"
| eval suspicious_flag=if(match(command_line,"(?i)(encodedcommand|executionpolicy\s+bypass|windowstyle\s+hidden)"),"Review","No keyword match")
| table _time host user process_name command_line suspicious_flag
```
Fields vary by sourcetype. These strings are suspicious clues, not proof.

Possible ATT&CK mappings when evidence supports them: T1110 Brute Force; T1110.003 Password Spraying; T1046 Network Service Discovery; T1059.001 PowerShell. Verify current mappings.

Alert workflow: validate search → Save As Alert → choose schedule/trigger → severity/notification → throttling/dedup → test. Avoid alert fatigue.

Exercises: write password-spray rule spec; list false positives; justify mapping; describe tuning.
