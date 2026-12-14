# Cloud-Based Log and Intrusion Detection System

![Wazuh](https://img.shields.io/badge/Wazuh-4.7.5-0078D4?style=for-the-badge&logo=wazuh&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows-11-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A centralized, cloud-based **Host Intrusion Detection System (HIDS)** and **SIEM** built with **Wazuh 4.7.5** on **AWS EC2** (`ap-south-1`). It collects, indexes, and correlates real-time security logs from heterogeneous **Windows 11** and **Ubuntu 24.04 LTS** endpoints, maps threats to **MITRE ATT&CK**, and detects SSH brute-force attacks and unauthorized file modifications in under 5 seconds.

---

## System Architecture

```mermaid
flowchart LR
    WIN["Windows 11 Agent<br/>Physical Laptop · i7-1255U<br/>Windows Event Logs"] -->|"TCP 1514 (Logs)<br/>TCP 1515 (Registration)"| MGR
    LIN["Linux EC2 Agent<br/>AWS EC2 t3.small · Ubuntu 24.04<br/>/var/log/auth.log · syslog · FIM /etc/"] -->|"AWS VPC (172.31.0.0/16)<br/>TCP 1514 / 1515"| MGR

    subgraph AWS["AWS EC2 Wazuh Server (m7i-flex.large · Ubuntu 24.04 LTS)"]
        MGR["Wazuh Manager<br/>Log Decoding & Custom Rules"] --> IDX["Wazuh Indexer<br/>OpenSearch Storage"]
        IDX --> DASH["Wazuh Dashboard<br/>Web UI & MITRE ATT&CK"]
    end

    ADMIN["Security Admin"] -->|"HTTPS 443<br/>(Restricted IP)"| DASH
```

### Key Highlights
- **Multi-Platform Monitoring:** Unified monitoring of both a physical **Windows 11** endpoint and a cloud **Ubuntu 24.04 LTS** EC2 instance.
- **Custom Detection Rules:** Custom rules in [`configs/local_rules.xml`](configs/local_rules.xml) for SSH brute-force (`Rule 100001`), Windows failed logins (`Rule 100002`), and FIM alerts (`Rule 100003`).
- **File Integrity Monitoring (FIM):** Real-time cryptographic checksum monitoring of `/etc/`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, and `/boot` via [`configs/ossec-fim.conf`](configs/ossec-fim.conf).
- **MITRE ATT&CK Mapping:** Automatic classification of detected events (`T1078`, `T1112`, `T1021`, `T1098`, `T1110`, `T1565`).
- **Real-Time Performance:** `258` alerts generated during the 24-hour test window with `< 5s` average alert response time.

---

## Repository Structure

```text
.
├── configs/
│   ├── local_rules.xml          # Custom Wazuh rules (SSH brute force, Windows logins, FIM)
│   └── ossec-fim.conf           # Syscheck / File Integrity Monitoring configuration
├── images/
│   ├── linux-agent-overview.jpg # Linux EC2 agent status, MITRE & PCI DSS view
│   ├── windows-agent-overview.jpg
│   ├── ssh-bruteforce-alerts.jpg
│   ├── auth-log-verification.jpg
│   ├── fim-integrity-monitoring.jpg
│   └── mitre-attck-dashboard.jpg
├── scripts/
│   └── setup-commands.md        # Deployment, version-pinning & attack simulation commands
├── CBIDS Final File.pdf         # Full 37-page technical project report
├── CBIDS.pptx                   # Project presentation slides
├── LICENSE                      # MIT License
└── README.md
```

---

## Custom Rules & FIM Configuration

### Custom Detection Rules ([`configs/local_rules.xml`](configs/local_rules.xml))
```xml
<rule id="100001" level="10" frequency="5" timeframe="120">
  <if_matched_sid>5760</if_matched_sid>
  <description>Brute force attack detected - Multiple failed SSH logins</description>
  <group>authentication_failures,pci_dss_10.2.4,pci_dss_10.2.5,</group>
</rule>
```
- **Rule `100001` (Level 10):** Triggers when `5` failed SSH logins (`SID 5760`) occur within `120` seconds.
- **Rule `100002` (Level 10):** Triggers on `5` failed Windows logins (`SID 18152`) within `120` seconds.
- **Rule `100003` (Level 7):** Alerts on unauthorized file creation/modification (`SID 554`) via `syscheck`.

Deployment and simulation commands are documented in [`scripts/setup-commands.md`](scripts/setup-commands.md).

---

## Quick Start (How to Re-Deploy)

1. **Clone this repository** on your AWS EC2 Wazuh Server (Ubuntu 24.04 LTS):
   ```bash
   git clone https://github.com/Rayat04/Cloud-based-ids-.git
   cd Cloud-based-ids-
   ```
2. **Install Wazuh 4.7.5 Server** (bypass Ubuntu 24.04 OS check with `-i` and bind Indexer to Private IP):
   ```bash
   curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
   sudo bash wazuh-install.sh --wazuh-indexer node-1 -i
   ```
3. **Apply Custom Rules & FIM Config:**
   - Copy [`configs/local_rules.xml`](configs/local_rules.xml) to `/var/ossec/etc/rules/local_rules.xml` on the Wazuh Manager and restart `wazuh-manager`.
   - Merge [`configs/ossec-fim.conf`](configs/ossec-fim.conf) into `/var/ossec/etc/ossec.conf` on the Linux Agent and restart `wazuh-agent`.
4. **Install & Pin Linux Agent (`4.7.5-1`)** and test with [`scripts/setup-commands.md`](scripts/setup-commands.md).

---

## Dashboard & Detection Results

### 1. Multi-Platform Agent Overview
| Linux EC2 Agent (`Ubuntu 24.04 LTS`) | Windows 11 Agent (`Windows 11 Home`) |
|---|---|
| ![Linux Agent Overview](images/linux-agent-overview.jpg) | ![Windows Agent Overview](images/windows-agent-overview.jpg) |

### 2. SSH Brute-Force Attack Simulation
Simulated consecutive failed SSH logins (`ssh fakeuser@172.31.46.155`) from the manager node. All failed attempts were logged in `/var/log/auth.log` and surfaced on the Wazuh Security Events dashboard in under 5 seconds.

| Wazuh Authentication Failure Alerts | `/var/log/auth.log` Verification |
|---|---|
| ![SSH Brute Force Alerts](images/ssh-bruteforce-alerts.jpg) | ![Auth Log Verification](images/auth-log-verification.jpg) |

### 3. File Integrity Monitoring & MITRE ATT&CK
| FIM / Syscheck Integrity Monitoring (`/etc/`) | MITRE ATT&CK Technique Mapping |
|---|---|
| ![FIM Integrity Monitoring](images/fim-integrity-monitoring.jpg) | ![MITRE ATT&CK Dashboard](images/mitre-attck-dashboard.jpg) |

---

## Testing Summary & Metrics

| Metric | Observed Result |
|---|---|
| Total Alerts Generated (24h window) | **258** |
| Authentication Failures Detected | **24** |
| Authentication Successes Tracked | **12** |
| Active Agents Monitored | **2** (Windows 11 + Linux EC2) |
| Average Alert Response Time | **< 5 seconds** |
| Dashboard Load Time | **< 3 seconds** |
| Critical Alerts (Level 12+) | **0** |

### MITRE ATT&CK Mapping
| Technique ID | Technique | Detected On |
|---|---|---|
| `T1078` | Valid Accounts | Windows Agent |
| `T1112` | Modify Registry | Windows Agent |
| `T1021` | Remote Services | Linux Agent |
| `T1098` | Account Manipulation | Both Agents |
| `T1110` | Brute Force | Linux Agent |
| `T1565` | Data Manipulation | Linux Agent |

---

## Infrastructure & Network Configuration

| Component | Platform / Spec | Role |
|---|---|---|
| **Wazuh Server** | AWS EC2 `m7i-flex.large` · Ubuntu 24.04 LTS · 30 GiB EBS · Elastic IP | Manager, OpenSearch Indexer, Dashboard |
| **Linux Agent** | AWS EC2 `t3.small` · Ubuntu 24.04 LTS · 8 GiB EBS | Log forwarding (`auth.log`, `syslog`) & FIM |
| **Windows Agent** | Physical Laptop · Intel i7-1255U · 16 GB RAM · Windows 11 | Windows Security & System Event Logs |

| Port | Protocol | Purpose | Access Scope |
|---|---|---|---|
| `22` | TCP | SSH Admin Access | Restricted to Admin IP |
| `443` | TCP | Wazuh Dashboard (HTTPS) | Restricted to Admin IP |
| `1514` | TCP | Agent Log Forwarding | Open to Agents |
| `1515` | TCP | Agent Registration | Open to Agents |
| `55000` | TCP | Wazuh REST API | Restricted to Admin IP |
| `9200` | TCP | OpenSearch Indexer | Internal Only |

---

## Challenges & Solutions

| Challenge | Root Cause | Solution |
|---|---|---|
| **OS Compatibility Failure** | Wazuh 4.7.5 installer flagged Ubuntu 24.04 LTS as unsupported | Passed `-i` ignore flag: `wazuh-install.sh --wazuh-indexer node-1 -i` |
| **Public IP `BindException`** | EC2 instances cannot bind directly to public Elastic IPs due to AWS NAT | Bound Wazuh Indexer to the EC2 **Private IP** (`172.31.37.142`) |
| **Agent Version Mismatch** | `apt` installed `4.14.5`, which failed to register with `4.7.5` server | Pinned exact version: `apt-get install wazuh-agent=4.7.5-1` |
| **Dynamic Public IP** | Stopping/starting EC2 changed public IP and broke connectivity | Assigned a static **AWS Elastic IP** |
| **FIM Initial Delay** | Alerts did not fire immediately after enabling `syscheck` | Waited for the initial FIM baseline scan to complete |

---

## Future Improvements
- **Active Response:** Configure Wazuh Active Response to automatically block brute-forcing source IPs.
- **Alert Notifications:** Integrate Email / Slack / SMS webhooks for high-severity alerts (Level 10+).
- **Threat Intelligence:** Connect VirusTotal or AlienVault OTX feeds to enrich IP and file-hash indicators.

---

## Full Documentation
- [Project Report (PDF)](CBIDS%20Final%20File.pdf) — Complete architecture, testing, security analysis, and troubleshooting documentation.
- [Presentation Slides (PPTX)](CBIDS.pptx) — Summary deck.

---

**Anush Rayat** · B.Tech CSE · IKGPTU Kapurthala · [MIT License](LICENSE)
