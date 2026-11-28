# 26 — BOTS V3 SETUP

Official source: https://github.com/splunk/botsv3

Check the current README for package availability, format, Splunk support, dependencies, and FULL variant. Do not repeat V1/V2 commands without confirming they apply to V3.

Use exact official download instructions. Verify checksum if published; identify archive format before extraction.

After onboarding:
```spl
index=<verified_bots_v3_index> earliest=0
| stats count by sourcetype source host
```
Inspect samples:
```spl
index=<verified_bots_v3_index> earliest=0
| head 20
```
Replace placeholders with verified index names. Confirm timestamps and fields before running detections.

Record source, package, checksum, extraction, dependencies, index, sourcetypes, event count, and validation.
