# IDRMS — Incident Detection and Response Management System

A lightweight, dependency-free Python engine that turns raw security logs into classified, correlated, and reportable incidents — integrated with **Wazuh SIEM** for live detection across a multi-machine lab.

> Built end-to-end: a working Wazuh deployment, three lab machines (Linux victim, Windows victim, attacker), 12 custom MITRE ATT&CK-mapped detection rules, and a live dashboard — not just a log parser.

---

## What it does

Most SIEM setups stop at "here are 400 alerts." IDRMS picks up from there:

1. **Collects** logs from multiple sources — live Wazuh alerts, raw SSH logs, packet captures (`.pcap`/`.pcapng`) — into one common event schema.
2. **Detects** using 12 rules, each tagged with a real [MITRE ATT&CK](https://attack.mitre.org/) technique ID.
3. **Correlates** related alerts (same source IP or host, within a time window) into a single incident instead of a wall of disconnected lines.
4. **Classifies** severity, priority, and — honestly — whether the evidence shows a *confirmed compromise* or just an *attempted, detected* attack.
5. **Reports**, generating a full incident write-up with CWE weakness category, CVSS v3.1 score, a NIST SP 800-61 response checklist, root cause, and lessons learned.

All of this runs on plain Python 3 — no database, no external services, nothing to install beyond the standard library.

---

## Architecture

```
┌──────────────┐      ┌──────────────┐      ┌─────────────────────────┐
│  Attacker VM │─────▶│  Victim VMs  │─────▶│   Wazuh Manager          │
│   (Kali)     │      │ (Linux/Win)  │      │  (agents forward logs)  │
└──────────────┘      └──────────────┘      └────────────┬────────────┘
                                                           │ alerts.json
                                                           ▼
                                              ┌─────────────────────────┐
                                              │   IDRMS Pipeline         │
                                              │ collect → detect →       │
                                              │ correlate → classify →   │
                                              │ report                   │
                                              └────────────┬────────────┘
                                                           ▼
                                      ┌────────────────────────────────┐
                                      │  Dashboard (serve.py)           │
                                      │  + Markdown/HTML incident       │
                                      │    reports                      │
                                      └────────────────────────────────┘
```

---

## Detection rules

| ID | Name | MITRE ATT&CK | Tactic | Fires when |
|----|------|--------------|--------|------------|
| R001 | Brute force login | T1110 | Credential Access | 5+ failed logins from one IP within 2 minutes |
| R002 | Successful login after brute force | T1110 | Credential Access | Login succeeds within 10 min of an R001 burst |
| R003 | Port scan | T1046 | Discovery | 15+ distinct ports from one IP within 60 seconds |
| R004 | Suspicious PowerShell | T1059.001 | Execution | Hidden window + encoded command |
| R005 | Privilege escalation | T1068 | Privilege Escalation | `sudo`/admin escalation event |
| R006 | New account created | T1136 | Persistence | New user account event |
| R007 | Privileged group change | T1098 | Persistence | User added to an admin/sudo group |
| R008 | Ransomware / malware activity | T1486 | Impact | 50+ file changes on one host within 60s |
| R009 | Web attack pattern | T1190 | Initial Access | SQLi / XSS / path traversal pattern in a request |
| R010 | Large outbound transfer | T1041 | Exfiltration | 100MB+ in one flow |
| R011 | Audit log cleared | T1070 | Defense Evasion | Security log cleared |
| R012 | Lateral movement | T1021 | Lateral Movement | Same account logs into 3+ hosts within 5 minutes |

Techniques without an automatic rule (credential dumping, DNS tunneling, ARP spoofing, steganography, and others) can still be logged through the built-in **analyst register** (`tools/log_incident.py`), so they appear as full incidents too.

---

## Quick start

```bash
# Run the full pipeline against the sample + any evidence in data/lab/
python3 run.py

# Serve the live dashboard
python3 serve.py --bind 0.0.0.0 --port 8000
```

Open `http://localhost:8000` to view the SOC dashboard — live incidents, detection rule attribution, outcome status (confirmed vs. attempted), and downloadable per-incident reports.

### Connecting to a live Wazuh deployment

```bash
export IDRMS_WAZUH_ALERTS=/var/ossec/logs/alerts/alerts.json
export IDRMS_EXCLUDE_HOSTS=attacker-hostname   # optional: filter out your own attack box's noise
python3 run.py
```

---

## Project structure

```
IDRMS_Unified_Project/
├── run.py                   # one-shot pipeline run
├── dashboard.py              # rebuild the dashboard only
├── serve.py                  # background web service for the live dashboard
├── idrms/
│   ├── schema.py              # common event format
│   ├── rules.py                # the 12 detection rules
│   ├── severity.py             # severity rulebook (Low → Critical, SLA timers)
│   ├── correlate.py            # alert correlation + outcome classification
│   ├── catalogue.py            # MITRE techniques, CWE map, CVSS scores, playbooks
│   ├── respond.py              # NIST SP 800-61 response checklist generator
│   ├── wazuh.py                 # Wazuh alerts.json → IDRMS event converter
│   ├── ingest.py                # SSH log / pcap parsers
│   ├── report.py                # Markdown + HTML incident report generator
│   ├── dashboard_html.py        # the single-file interactive dashboard
│   └── pipeline.py              # ties it all together
├── tools/
│   └── log_incident.py         # manual analyst register for uncovered techniques
├── data/
│   ├── lab/                     # your SSH logs, packet captures, manual incident log
│   └── wazuh/                   # sample Wazuh alerts for testing without a live server
├── rules/                       # auto-generated: rule docs, severity rulebook
├── output/                      # auto-generated: dashboard.html, reports, CSV tracker
└── tests/
    └── test_idrms.py            # 12 automated tests covering rules, parsers, pipeline
```

---

## Sample incident report

Every incident includes:

- **Attack type**, **Outcome** (confirmed compromise vs. attempted), and **Period** in local time
- **CWE** weakness category (e.g. `CWE-307 — Improper Restriction of Excessive Authentication Attempts`)
- **CVE**: honestly marked N/A where the detection identifies a technique (TTP), not a specific product vulnerability
- **CVSS v3.1** score and vector per matched rule
- Full **timeline**, raw **evidence**, a **NIST SP 800-61 mitigation checklist**, root cause, and lessons learned

---

## Tech stack

- **Python 3** (standard library only — no pip dependencies to run the core pipeline)
- **Wazuh** — open-source SIEM for live log collection and alerting
- **MITRE ATT&CK** — technique mapping for every detection rule
- **NIST SP 800-61** — incident response framework for the generated checklists

---

## Tests

```bash
python3 -m unittest discover -s tests -t .
```

12 tests covering rule logic, log parsers, the Wazuh converter, correlation, and a full end-to-end pipeline run.

---

## Known limitations / roadmap

- Single-tenant: one shared dashboard and password, no per-user accounts yet
- Detection is advisory only — it never takes automatic response action (no auto-blocking, no account lockout)
- Rule thresholds were tuned on lab/simulated data and would need retuning against real production traffic
- Planned: multi-user roles, Active Directory attack-path detection, automatic low-risk response actions

---

## Author-Manmohan Sharma

Built as a hands-on cybersecurity project to learn SOC detection engineering, SIEM integration, and incident response reporting from the ground up — not from a pre-built tool.
