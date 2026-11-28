# 02 — SPLUNK ARCHITECTURE

## Components
- **Forwarder:** collects/sends data from a source system.
- **Indexer:** receives, parses/indexes, stores, and serves events.
- **Search Head:** search interface and search coordination.
- **Deployment Server:** distributes configuration to supported forwarders.
- **License Manager:** manages licensing functions.
- **Cluster Manager:** coordinates clustered indexer environments.
- **Monitoring Console:** monitors deployment health.

A small lab can combine search and indexing roles on one instance; this is not equivalent to a distributed enterprise deployment.

## Simplified flow
```text
Data source -> Input/Forwarder -> Parsing/Indexing -> Index
            -> Search Head -> Investigation / Dashboard / Alert
```

## Verify the lab
```bash
hostname
hostname -I
sudo ss -lntp | grep -E ':8000|:8089'
ps -eo user,pid,cmd | grep '[s]plunkd'
df -h /
```
Port 8000 is normally Splunk Web; 8089 is normally the management API. Restrict access to trusted networks.

Recorded start command:
```bash
sudo -u splunk /opt/splunk/bin/splunk start
sudo -u splunk /opt/splunk/bin/splunk status
```
Systemd auto-start was not confirmed; verify:
```bash
sudo systemctl status Splunkd.service --no-pager
sudo systemctl is-enabled Splunkd.service
```

## Exercises
1. Explain forwarder vs indexer vs search head.
2. Draw an endpoint-log data path.
3. Verify ports and service state and record results.
