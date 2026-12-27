# CIDRMS-Project
Designed and built a Python-based SOC detection and incident response engine (IDRMS) integrating with Wazuh SIEM across a 3-machine lab (Ubuntu, Kali Linux, Windows 11), automatically converting raw security logs into classified, reportable incidents
Implemented 12 custom detection rules mapped to MITRE ATT&CK techniques (brute force, port scanning, privilege escalation, persistence, lateral movement), each scored with CVSS v3.1 and categorized by CWE weakness type
Built an alert correlation engine that groups related multi-stage attacks into a single incident and classifies outcomes (confirmed compromise vs. attempted-only) based on evidence, reducing alert fatigue and false-positive noise
Simulated and validated real attack scenarios (SSH/SMB brute force, network reconnaissance, encoded PowerShell execution, unauthorized account creation) end-to-end from attack execution through live Wazuh detection to automated incident reporting
Developed an interactive web dashboard displaying real-time incidents, detection rule attribution, and NIST SP 800-61–aligned response checklists, with exportable incident reports
