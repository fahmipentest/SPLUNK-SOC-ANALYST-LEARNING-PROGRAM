[README.md](https://github.com/user-attachments/files/35550741/README.md)
# SPLUNK SOC ANALYST LEARNING PROGRAM
**Target:** preparation toward **Splunk Certified Cybersecurity Defense Analyst (CCDA)**.

This is an independent practical learning repository, not an official Splunk course or a guarantee of exam coverage. The latest Splunk training catalog, certification page, and exam guide remain authoritative.

## Outcomes
- Explain SIEM and Splunk architecture.
- Search, filter, transform, enrich, and correlate events using SPL.
- Investigate authentication, endpoint, network, and application telemetry.
- Build detection logic, dashboards, reports, and alerts.
- Investigate BOTS V1/V2/V3 and write evidence-based reports.

## Learning phases
| Phase | Focus |
|---|---|
| FASE 1 | Splunk and SPL fundamentals |
| FASE 2 | Advanced SPL and SOC investigations |
| FASE 3 | BOTS V1/V2/V3 setup, validation, and investigations |
| Later | Advanced case studies and CCDA-oriented review |

## Recorded lab baseline
- VirtualBox 7.2.6; Ubuntu Server VM; Bridged Adapter.
- Native Splunk Enterprise (not Docker), recorded version 10.6.2.5 build `b07ce3b48d58`.
- Install path `/opt/splunk`; Linux user `fahmipentest`; service user `splunk`.
- Splunk Web TCP 8000; management API TCP 8089. Never expose 8089 publicly.
- Verify current IP, service, ports, and storage before relying on old notes.

## How to use
Complete lessons in order. Run the SPL, inspect results, explain the output, record evidence, then complete exercises. Many examples use `makeresults` and are synthetic demonstrations—not real incident evidence.

## Important cautions
- Detection thresholds are illustrative and must be tuned.
- A suspicious indicator is a lead, not proof of compromise.
- An IOC lookup miss does not prove safety.
- BOTS is historical/prepared data, not live telemetry from your current network.
- Do not download large archives before storage and compatibility preflight.
- Do not commit BOTS archives, Splunk indexes, credentials, or secrets to GitHub.

## Official references
- Splunk training: https://www.splunk.com/en_us/training/course-catalog.html
- Splunk docs: https://docs.splunk.com/
- BOTS project: https://github.com/splunk/bots
- BOTS V1: https://github.com/splunk/botsv1
- BOTS V2: https://github.com/splunk/botsv2
- BOTS V3: https://github.com/splunk/botsv3
