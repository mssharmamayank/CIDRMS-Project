# INC-2026-003: TEAM LAB: port scan (KALI-LAB capture)

- **Severity / priority:** Low / P4
- **Attack type:** Port scan
- **Outcome:** Attempted - detected, no confirmed compromise in available evidence
- **Period:** 2026-12-23 20:28 IST to 2026-12-23 20:28 IST
- **Hosts:** 192.168.40.130   **Source IPs:** 192.168.40.131
- **Rules fired:** R003   **Tactics:** Discovery
- **SLA:** respond within 1440 min, contain within 4320 min

## CWE (Common Weakness Enumeration)

- CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor

## CVE (Common Vulnerabilities and Exposures)

- N/A - this detection identifies an attack technique (TTP), not a specific CVE-numbered software vulnerability.

## CVSS v3.1 score

- R003: **5.3** (Medium) - `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`

## Summary

1 related alerts were grouped into this incident. Severity reasoning: highest base severity = Low.

## Timeline (IST)

- `2026-12-23 20:28 IST` [simulated response] Detection and analysis
- `2026-12-23 20:28 IST` Alert R003 Port scan: 1107 event(s) on 192.168.40.130 from 192.168.40.131
- `2026-12-24 06:04 IST` [simulated response] Triage complete
- `2026-12-25 22:52 IST` [simulated response] Containment
- `2026-12-25 23:52 IST` [simulated response] Eradication
- `2026-12-26 01:52 IST` [simulated response] Recovery
- `2026-12-27 22:52 IST` [simulated response] Post-incident activity

## Evidence

**R003 Port scan** (1107 events, host 192.168.40.130, source 192.168.40.131)
  - 2026-12-23T14:58:09.100 192.168.40.130 SYN 192.168.40.131 -> 192.168.40.130:199
  - 2026-12-23T14:58:09.100 192.168.40.130 SYN 192.168.40.131 -> 192.168.40.130:143
  - 2026-12-23T14:58:10.449 192.168.40.130 SYN 192.168.40.131 -> 192.168.40.130:524

## Mitigations (NIST SP 800-61 response checklist)

**Detection and analysis**
- [x] Confirm the alert is real (check the raw evidence)  *(simulated)*
- [x] Record the first and last event time  *(simulated)*
- [x] Assign severity and owner  *(simulated)*
**Containment**
- [x] Block or rate-limit the scanning source  *(simulated)*
- [x] Confirm which ports answered the scan  *(simulated)*
**Eradication**
- [x] Close ports that do not need to be open  *(simulated)*
- [x] Review services that answered  *(simulated)*
**Recovery**
- [x] Re-scan from a trusted host to confirm the exposure is gone  *(simulated)*
**Post-incident activity**
- [x] Write the incident report  *(simulated)*
- [x] Hold a lessons-learned meeting within 5 days  *(simulated)*
- [x] Update detection rules if a gap was found  *(simulated)*

## Root cause

- Unneeded services were reachable from the scanning source.

## Lessons learned

- Keep an inventory of open ports
- Segment the network
- Log firewall drops
