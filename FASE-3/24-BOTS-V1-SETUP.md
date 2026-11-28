[24-BOTS-V1-SETUP.md](https://github.com/user-attachments/files/35551038/24-BOTS-V1-SETUP.md)
# 24 — BOTS V1 SETUP

Official source: https://github.com/splunk/botsv1

Read the current README/release instructions. Do not rely on remembered historic S3 links, archive names, or checksums.

Before downloading, confirm:
- intended FULL package;
- archive format and extracted size;
- Splunk version/dependencies;
- whether package contains raw data, pre-indexed data, app, or environment;
- official index/onboarding procedure.

Use only the exact official download command/URL. Verify published checksum. Identify archive type first:
```bash
sha256sum <archive>
file <archive>
```
Use archive listing/extraction commands only after confirming format and official instructions. Keep archive until extraction, integrity, and Splunk validation pass.

After onboarding, use verified index:
```spl
index=<verified_bots_v1_index> earliest=0
| stats count by sourcetype source host
```
Replace placeholder only after confirming actual index. Completion: source/version recorded, checksum verified, structure checked, onboarding done, events searchable, limitations documented.
