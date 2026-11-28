[Uploading 10-TRANSACTION.md…]()
# 10 — TRANSACTION

`transaction` groups related events using common fields and optional time/sequence constraints. It can reconstruct a session-like sequence but may be resource-intensive.

Options:
- `maxspan`: maximum total transaction duration.
- `maxpause`: maximum gap between consecutive events.
- `startswith` / `endswith`: start/end conditions.
- `keepevicted` and `unifyends`: additional grouping behavior; consult documentation for exact version-specific semantics.

```spl
index=security
| transaction username src_ip maxspan=10m
    startswith=eval(action="failed")
    endswith=eval(action="success")
```

Validate fields and timestamps first. `duration`, `eventcount`, and event lists can help inspect grouped events.

Limitations: bad grouping fields merge unrelated activity; time boundaries split sessions; the command can be expensive. Prefer `stats`, `eventstats`, or `streamstats` when they answer the question.

Exercises: create failed-to-success sequence; change `maxspan`; explain why a transaction does not prove a real session or attack.
