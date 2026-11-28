# LAB ARCHITECTURE — SPLUNK

Recorded environment: VirtualBox 7.2.6; Ubuntu Server; Bridged Adapter; native Splunk Enterprise 10.6.2.5 build `b07ce3b48d58`; `/opt/splunk`; Linux user `fahmipentest`; service account `splunk`; Web TCP 8000; management API TCP 8089.

This is a historical record, not a live inspection. Verify current IP and interface:
```bash
hostname -I
ip -br address
ip route
```

Start/status:
```bash
sudo -u splunk /opt/splunk/bin/splunk start
sudo -u splunk /opt/splunk/bin/splunk status
```
Process/ports:
```bash
ps -eo user,pid,cmd | grep '[s]plunkd'
sudo ss -lntp | grep -E ':8000|:8089'
```
Systemd auto-start was not confirmed:
```bash
sudo systemctl status Splunkd.service --no-pager
sudo systemctl is-enabled Splunkd.service
```

Security: do not expose 8089 publicly; use strong credentials; restrict Web/management access; snapshot before major dataset changes; monitor disk; never commit secrets or data archives to GitHub.
