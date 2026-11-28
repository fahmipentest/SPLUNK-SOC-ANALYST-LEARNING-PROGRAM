# 28 — BOTS INVESTIGATION PLAYBOOK

Workflow: read scenario/hypothesis → identify index/time range → discover sourcetypes/fields → search initial indicator → pivot across user/host/IP/process/URL/time → correlate sources → test benign explanations → record evidence/confidence → report.

Discovery:
```spl
index=<verified_bots_index> earliest=0
| stats count by sourcetype
| sort - count
```
```spl
index=<verified_bots_index> earliest=0
| stats count by host
| sort - count
```
```spl
index=<verified_bots_index> earliest=0
| head 100
| fieldsummary
```

If actual normalized fields exist:
```spl
index=<verified_bots_index> earliest=0
| stats count
        count(eval(action="failed")) AS failures
        count(eval(action="success")) AS successes
        dc(user) AS distinct_users
        by src_ip
| sort - failures
```

Network pattern:
```spl
index=<verified_bots_index> earliest=0
| stats count dc(dest_port) AS distinct_ports values(dest_port) AS ports by src_ip dest_ip
| sort - distinct_ports
```

IOC enrichment:
```spl
index=<verified_bots_index> earliest=0
| lookup threat_intel source_ip OUTPUT reputation threat_type
| where isnotnull(reputation)
| table _time host user source_ip reputation threat_type
```

These are templates. Discover actual field names/semantics first. Distinguish observed facts, inference, unconfirmed hypotheses, missing evidence, and benign alternatives. An IOC match or threshold alone does not prove compromise.
