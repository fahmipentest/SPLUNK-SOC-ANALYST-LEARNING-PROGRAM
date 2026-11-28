[03-SPL-FUNDAMENTALS.md](https://github.com/user-attachments/files/35550818/03-SPL-FUNDAMENTALS.md)
# 03 — SPL FUNDAMENTALS

SPL is a left-to-right pipeline. The pipe `|` passes results to the next command.

```spl
index=_internal
| head 20
| fields _time host source sourcetype
| sort - _time
```
This searches internal data, limits output, retains selected fields in the result stream, then sorts newest first.

Command families:
- Generating: `makeresults`
- Streaming: `eval`, `fields`, `rename`
- Filtering: `search`, `where`, `regex`
- Transforming: `stats`, `timechart`
- Formatting: `table`

Synthetic example:
```spl
| makeresults count=5
| streamstats count AS id
| eval username=case(id=1,"alice",id=2,"bob",id=3,"alice",id=4,"carol",true(),"bob")
| eval action=if(id=3 OR id=5,"failed","success")
| table id username action
```

Core commands: `table`, `fields`, `rename`, `sort`, `head`, `tail`, `dedup`, `search`, `where`, `eval`, `if`, `case`.

Important:
- `stats` transforms events into aggregate rows.
- `dedup` changes search results; it does not delete indexed events.
- Ordering affects which event `dedup` retains; sort intentionally.
- `fields` does not mean fewer indexed events were read from disk.
- `case()` checks conditions in order; put specific cases first.

Exercises: create events, count by username, sort descending, compare `sort` before/after `dedup`, and explain the differences.
