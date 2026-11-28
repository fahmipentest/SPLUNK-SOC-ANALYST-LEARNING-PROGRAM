[05-FIELD-MANIPULATION.md](https://github.com/user-attachments/files/35550842/05-FIELD-MANIPULATION.md)
# 05 — FIELD MANIPULATION

Fields make raw events useful for filtering, grouping, enrichment, and correlation. Common examples: `user`, `src_ip`, `dest_ip`, `action`, `process_name`, `status`.

```spl
| makeresults count=4
| streamstats count AS id
| eval username=case(id=1,"alice",id=2,"bob",id=3,"",true(),null())
| eval normalized_user=coalesce(username,"unknown")
| eval result=if(normalized_user="unknown","needs_review","identified")
| table id username normalized_user result
```

- `eval` creates/modifies fields.
- `rename old AS new` renames.
- `coalesce(a,b,...)` returns first non-NULL value.
- `if()` returns one of two values.
- `case()` returns the value for the first true condition.

Normalization example:
```spl
...
| eval user=coalesce(user,username,account_name)
| eval src_ip=coalesce(src_ip,source_ip,client_ip)
```
Only combine fields after verifying they have the same meaning. Empty string and NULL are not always equivalent.

Exercises: normalize two possible username fields; create a conditional label; explain semantic risks of normalization.
