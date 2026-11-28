# 23 — LAB STORAGE AND PREFLIGHT

The previously recorded Ubuntu root filesystem was about 58 GB with roughly 41 GB free, while the VirtualBox virtual disk was configured at 120 GB dynamically allocated. These are different storage layers. Re-check current state before downloading.

Read-only checks:
```bash
df -h /
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
sudo pvs
sudo vgs
sudo lvs
sudo du -sh /opt/splunk
sudo du -sh /opt/splunk/var
```

Splunk health:
```bash
sudo -u splunk /opt/splunk/bin/splunk status
ps -eo user,pid,cmd | grep '[s]plunkd'
sudo ss -lntp | grep -E ':8000|:8089'
```

Systemd was not confirmed:
```bash
sudo systemctl status Splunkd.service --no-pager
sudo systemctl is-enabled Splunkd.service
```

Plan space for archive + extracted files + temporary files + Splunk index storage + OS + safety margin. Keep the archive until extraction and onboarding checks pass.

A larger VirtualBox disk does not automatically expand partition, PV, LV, or filesystem. Do not run `pvresize`, `lvextend`, or filesystem resize commands before inspecting layout and taking a backup/snapshot.

Proceed only when official package, format, expected size, compatibility, free space, and backup plan are known.
