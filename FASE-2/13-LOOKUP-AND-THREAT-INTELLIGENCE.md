# 13 — LOOKUP AND THREAT INTELLIGENCE

Example CSV (simulated reference data, not a live feed):
```csv
source_ip,reputation,threat_type
185.220.101.1,Malicious,Tor Exit Node
45.155.205.10,Malicious,Brute Force
103.152.118.10,Suspicious,Scanning Activity
8.8.8.8,Clean,Public DNS
1.1.1.1,Clean,Public DNS
```

In Splunk Web: Settings → Lookups → upload lookup table file → create file-based lookup definition named `threat_intel`. Labels may differ by version.

Read:
```spl
| inputlookup threat_intel.csv
```
Enrich:
```spl
index=security
| lookup threat_intel source_ip OUTPUT reputation threat_type
| table _time user source_ip reputation threat_type
```
`OUTPUT` can replace fields; `OUTPUTNEW` only adds when the field is absent. `inputlookup` reads; `outputlookup` writes and must be used carefully.

Handle missing match:
```spl
index=security
| lookup threat_intel source_ip OUTPUT reputation threat_type
| eval reputation=coalesce(reputation,"Unknown / no match")
```

MISP concept: authorized IOC export/sync → normalize → lookup → enrich → detection/investigation. Track source, confidence, first/last seen, and expiry. Exercises: configure CSV; compare OUTPUT/OUTPUTNEW; explain unknown != safe.
