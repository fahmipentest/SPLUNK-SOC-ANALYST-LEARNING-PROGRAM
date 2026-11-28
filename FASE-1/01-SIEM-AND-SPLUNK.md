[01-SIEM-AND-SPLUNK.md](https://github.com/user-attachments/files/35550785/01-SIEM-AND-SPLUNK.md)
# 01 — SIEM AND SPLUNK

## SIEM
Security Information and Event Management centralizes security telemetry, makes it searchable, supports correlation/detection, and helps analysts investigate. Typical stages: collection → parsing/normalization → indexing/storage → search → detection → alert → investigation → reporting.

A SIEM does not automatically know whether an event is malicious. Telemetry quality, detection logic, context, and analyst validation matter.

## Splunk concepts
- **Event:** an individual record/occurrence.
- **Index:** logical storage location for indexed events.
- **Source:** origin such as a file or input.
- **Sourcetype:** classification of the data format.
- **Host:** system associated with an event.
- **Field:** extracted name/value such as `src_ip=192.0.2.5`.
- **SPL:** Search Processing Language.

## SOC L1 workflow
1. Receive alert.
2. Validate matching events and time range.
3. Identify user, host, IP, application, and time.
4. Pivot to related events.
5. Test malicious and benign explanations.
6. Document evidence, uncertainty, and impact.
7. Escalate or close according to procedure.

## First search
```spl
index=_internal
| head 10
| table _time host source sourcetype
```
`index=_internal` searches Splunk internal operational data; `head` limits results; `table` selects displayed fields.

Synthetic example:
```spl
| makeresults
| eval analyst="SOC L1", task="First SPL search", status="learning"
| table analyst task status
```
`makeresults` creates temporary search results; it does not index data.

## Exercises
1. Explain event, field, index, source, and sourcetype.
2. Describe the SOC L1 workflow.
3. Explain which query above is synthetic.
4. Why is an alert not automatically proof of compromise?
