# Yohan Cédric Landji

**Security Analyst — SOC & Detection Engineering** <br>
Bremen, Germany · Open to Security Analyst and SOC roles in DE · French (native), German, English

[![ISC2 CC](https://img.shields.io/badge/ISC2-Certified%20in%20Cybersecurity-00a651?style=for-the-badge&logo=isc2&logoColor=white)](https://www.credly.com/badges/12c8d4ce-3e75-4b4b-a603-6a03796f0d9b/public_url)
[![CASA](https://img.shields.io/badge/APIsec-CASA-blue?style=for-the-badge)](https://www.credly.com/badges/71cbe68b-112e-444f-a7b9-d8241f8773ae/public_url)
[![Security+](https://img.shields.io/badge/CompTIA-Security%2B%20(in%20progress)-e4002b?style=for-the-badge&logo=comptia&logoColor=white)](https://www.comptia.org/certifications/security)

I triage alerts and investigate malicious endpoint and network activity in Elastic, and turn what I find into tested detections. Everything here is built in my own labs and documented, including what didn't work.

## Core Stack

![Elastic Stack](https://img.shields.io/badge/Elastic%20Stack-SIEM-005571?style=flat-square&logo=elastic&logoColor=white)
![Elastic Defend](https://img.shields.io/badge/Elastic%20Defend-EDR-FEC514?style=flat-square&logo=elastic&logoColor=black)
![KQL](https://img.shields.io/badge/KQL-Kibana%20Query%20Language-005571?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon%20%26%20Windows%20Event%20Logs-Endpoint%20Telemetry-0078D6?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-IDS-EF3B2D?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-PCAP%20Analysis-1679A7?style=flat-square)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-0E83CD?style=flat-square)
![Greenbone](https://img.shields.io/badge/Greenbone%20%2F%20OpenVAS-Vulnerability%20Scanning-66C430?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=flat-square)
![EQL](https://img.shields.io/badge/EQL-Event%20Query%20Language-005571?style=flat-square)
![Sigma](https://img.shields.io/badge/Sigma-Detection%20Rules-008080?style=flat-square)

**Also used:** Atomic Red Team · Zeek · Snort · Graylog · CyberChef · Docker · WireGuard · Hetzner Cloud · Kali · Ubuntu/Debian · Windows 10 · Apache · rsyslog · Git · GPG · GitHub Actions · Python · draw.io

## Projects

**[SOC Triage Journal](https://github.com/cyberlandji/soc-triage-journal)** — Blind L1 alert triage in Elastic. The answer key is encrypted and committed before each run, so verdicts can't be corrected afterwards. Reports and mistakes are published as they are.

**[Prism Box](https://github.com/cyberlandji/prism-box)** — Cloud-hosted Elastic SIEM + EDR lab. An 11-step Lumma Stealer chain emulated with Atomic Red Team and traced through endpoint and SIEM evidence.

**[Vulnerability Scan Lab](https://github.com/cyberlandji/vuln-scan-lab)** — Greenbone vs Metasploitable 2 on an isolated network. Findings prioritised by CISA KEV, EPSS and exposure instead of CVSS alone, 5 fixes with before/after evidence, verified by rescan — including the scan's own blind spots.

**[Operation PCAP Autopsy](https://github.com/cyberlandji/operation-pcap-autopsy)** — Four real malware infections (STRRAT, Lumma Stealer, GhostWeaver, NetSupport RAT) reconstructed from network captures and mapped to MITRE ATT&CK.

**[The Forge](https://github.com/cyberlandji/the-forge)** — 38 Suricata rules replayed on every push against malicious and benign traffic. Pipeline built with AI assistance; rules and test cases are my own.
[![CI](https://github.com/cyberlandji/the-forge/actions/workflows/suricata.yml/badge.svg)](https://github.com/cyberlandji/the-forge/actions/workflows/suricata.yml)

**[SigmaHQ PR #6110](https://github.com/SigmaHQ/sigma/pull/6110)** — Network-layer detection for NetSupport Manager RAT C2, derived from PCAP Autopsy. Under maintainer review.

**[Operation Iron Watch](https://github.com/cyberlandji/operation-iron-watch-03)** — SOC lab series: Snort IDS, Graylog log management, DMZ hardening with a full log pipeline.

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yohan%20Cédric%20Landji-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yohan-cedric-landji)
