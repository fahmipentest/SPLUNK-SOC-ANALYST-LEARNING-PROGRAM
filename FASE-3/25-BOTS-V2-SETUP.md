# 25 — BOTS V2 SETUP

Official source: https://github.com/splunk/botsv2

The planned order is V2 first, but only after storage preflight. Re-check:
```bash
df -h /
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
sudo pvs
sudo vgs
sudo lvs
```

Confirm FULL package, current official download method, archive format, extracted size, Splunk compatibility, and dependencies. Do not use old or guessed links. Verify checksums when provided and keep the archive until validation succeeds.

Follow V2-specific onboarding instructions; do not assume the package is raw logs or uses the same procedure as V1/V3.

Validation:
```spl
index=<verified_bots_v2_index> earliest=0
| stats count by sourcetype source host
```

Record release, FULL/Attack Only, package/archive sizes, checksum, onboarding method, index/sourcetypes, event count, and warnings.
