<p align="center">
  <img src="assets/banner.svg" alt="Sophos XDR MDR Investigation Lab" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sophos-Intercept_X_XDR-0058A3?style=for-the-badge" alt="Sophos XDR">
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-C8102E?style=for-the-badge" alt="MITRE ATT&CK">
  <img src="https://img.shields.io/badge/osquery-Live_Discover-4B32C3?style=for-the-badge" alt="osquery">
  <img src="https://img.shields.io/badge/Wireshark-Network_Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark">
  <img src="https://img.shields.io/badge/Windows_11-Event_Logs-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows Event Logs">
  <img src="https://img.shields.io/badge/Kali_Linux-Attacker-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux">
</p>

# 🛡️ Sophos XDR Home Lab — MDR Threat Analyst Workflow

**Attack → Detect → Hunt → Triage → Report** on a Windows 11 endpoint protected by **Sophos Intercept X Advanced with XDR**, investigated the way a Sophos MDR Threat Analyst works a case.

> ⚠️ **Authorized lab simulation.** Every action in this repo was run in an isolated VirtualBox Internal Network against virtual machines I own. Attacks used native Windows/Kali commands with benign payloads (`calc.exe`, `Write-Host`). Do not run these commands on systems you are not authorized to test.

## 📑 Contents

[At a glance](#-at-a-glance) · [Attack flow](#%EF%B8%8F-attack-flow) · [Results](#-results) · [Evidence](#-evidence-highlights) · [Architecture](#%EF%B8%8F-lab-architecture) · [Skills](#-skills-demonstrated-mapped-to-the-sophos-threat-analyst-1-role) · [Repo structure](#-repository-structure) · [Lessons](#-lessons-learned)

---

## 📌 At a glance

| | |
|---|---|
| **Analyst** | Ivan Yamoah Boakye |
| **Platform** | Sophos Central — Intercept X Advanced with XDR (30-day trial) |
| **Victim** | Windows 11 (ARM64) — `DESKTOP-TRF9U79` — 10.10.10.10 |
| **Attacker** | Kali Linux — 10.10.10.20 |
| **Techniques simulated** | 5 (Execution, Stealth, Persistence, Defense Impairment, Credential Access) |
| **Sophos detections triaged** | 9 — all resolved as True Positive |
| **Caught by hunting only** | 2 of 5 techniques (no alert fired) |
| **Report** | [Technical incident report](reports/01-technical-incident-report.md) · [Executive summary](reports/02-executive-summary.md) |

---

## ⚔️ Attack flow

How the simulated intrusion progressed, and where Sophos alerted (🟢) versus where only hunting found it (🟠).

```mermaid
flowchart LR
    A["01 · Encoded PowerShell<br/>T1059.001 · T1027.010<br/>Execution / Stealth"]:::hunt
    B["02 · Scheduled task<br/>T1053.005<br/>Persistence"]:::hunt
    C["03 · Run key<br/>T1547.001<br/>Persistence"]:::alert
    D["04 · Clear Security log<br/>T1685.005<br/>Defense Impairment"]:::alert
    E["05a · Create labvictim<br/>T1136.001<br/>Persistence"]:::alert
    F["05b · RDP brute force<br/>T1110.001<br/>Credential Access"]:::alert
    A --> B --> C --> D --> E --> F
    classDef alert fill:#14532d,stroke:#22c55e,color:#f0fdf4
    classDef hunt fill:#7c2d12,stroke:#f97316,color:#fff7ed
```

| Legend | Meaning |
|---|---|
| 🟢 Green | Sophos raised a detection |
| 🟠 Orange | **No alert**; found only by threat hunting |

---

## 🎯 Results

| # | Technique | MITRE | Sophos alert? | Found by hunting? | Verdict |
|---|---|---|---|---|---|
| 01 | Encoded PowerShell | T1059.001 · T1027.010 | ❌ No | ✅ Event 4104 | **True positive.** Encoded command executed; found only through hunting. |
| 02 | Scheduled task persistence | T1053.005 | ❌ No | ✅ osquery `scheduled_tasks` | **True positive.** Logon-triggered task `LabUpdaterT1053` found live. |
| 03 | Run key persistence | T1547.001 | ✅ 3 detections | ✅ osquery `startup_items` | **True positive.** Sophos and the hunt both caught the Run key. |
| 04 | Clear Windows Security log | T1685.005 | ✅ "Windows Security Event Log Cleared" | ✅ Event 1102 | **True positive.** Log-clearing defense impairment correctly flagged. |
| 05 | RDP brute force | T1110 (T1110.001) | ✅ 5 detections on account prep | ✅ 10 × Event 4625 + Wireshark | **True positive.** Password cracked in 4 seconds; failed logons from 10.10.10.20 match the Wireshark capture. |

**Key finding:** 2 of 5 techniques produced **no alert**. They were only uncovered by hypothesis-driven hunting. That is the gap an MDR analyst exists to close.

---

## 📸 Evidence highlights

| Sophos Security Operations — 9 detections | Hydra cracks `labvictim` in 4 seconds |
|---|---|
| ![Detections](screenshots/shot-19-sophos-secops-detections.png) | ![Hydra](screenshots/shot-17-hydra-rdp-cracked.png) |
| **Live Discover hunt — scheduled task (no alert fired)** | **Wireshark — brute-force traffic on 3389** |
| ![Schtask hunt](screenshots/shot-07-livediscover-schtask-hunt.png) | ![Wireshark](screenshots/shot-18-wireshark-rdp-bruteforce-traffic.png) |
| **Event 4625 — failed logons from 10.10.10.20** | **Triage — resolving as True Positive** |
| ![4625](screenshots/shot-20-windows-4625-failed-logons.png) | ![Resolved](screenshots/shot-19e-all-detections-resolved.png) |

All 51 screenshots: [`screenshots/`](screenshots/)

---

## 🗺️ Lab architecture

```mermaid
flowchart LR
    subgraph MAC["Apple Silicon Mac — VirtualBox"]
        K["Kali Linux<br/>Attacker<br/>eth1: 10.10.10.20"]
        W["Windows 11 ARM<br/>DESKTOP-TRF9U79<br/>Ethernet 2: 10.10.10.10<br/>Sophos agent"]
        K <-- "Internal Network<br/>SOC-Lab-Internal (no internet)" --> W
    end
    W -- "Adapter 1: NAT<br/>telemetry upload" --> SC["Sophos Central<br/>XDR · Live Discover · Data Lake<br/>Security Operations Detections"]
    K -. "Wireshark live capture on eth1" .-> P["Wireshark<br/>(analysed live)"]
```

- **Adapter 1 (NAT):** internet access, so the Sophos agent can reach Sophos Central.
- **Adapter 2 (Internal Network `SOC-Lab-Internal`):** isolated VM-to-VM segment. All attacks and packet captures run here.

Full build steps: [`setup/lab-setup.md`](setup/lab-setup.md)

---

## 🧰 Skills demonstrated (mapped to the Sophos Threat Analyst 1 role)

| Job requirement | Where it is shown |
|---|---|
| Windows event logs | 4104, 1102, 4625, 4688 analysis, plus Sysmon — [report §5](reports/01-technical-incident-report.md#5-threat-hunting) |
| Threat hunting | Hypothesis → query → result for every technique — [`hunts/`](hunts/hunt-queries.md) |
| osquery + SQL (Live Discover) | Live endpoint queries plus Data Lake (Trino SQL) — [`hunts/`](hunts/hunt-queries.md) |
| Obfuscation / persistence / defense evasion | Attacks 01–04 — [`attacks/`](attacks/attack-commands.md) |
| MITRE ATT&CK | Tactic → technique → sub-technique — [`mitre/`](mitre/mitre-mapping.md) |
| Network monitoring / Wireshark | RDP brute-force capture, correlated with 4625 — [report §7](reports/01-technical-incident-report.md#7-network-analysis) |
| Incident response | Triage, verdicts, containment plan — [report §10](reports/01-technical-incident-report.md#10-response--recommendations) |
| PowerShell | Logging setup, encoded commands, log hunting |
| Technical + executive writing | [Technical report](reports/01-technical-incident-report.md) · [Executive summary](reports/02-executive-summary.md) |

---

## 📂 Repository structure

```
sophos-xdr-mdr-lab/
├── README.md                          ← you are here
├── assets/banner.svg                  README banner
├── reports/
│   ├── 01-technical-incident-report.md   full MDR case report
│   └── 02-executive-summary.md           one-page summary for management
├── setup/lab-setup.md                 VM, network, logging, Sophos deployment
├── attacks/attack-commands.md         the 5 techniques, command by command
├── hunts/hunt-queries.md              osquery / Data Lake / PowerShell hunts
├── mitre/mitre-mapping.md             ATT&CK mapping + detection coverage
├── iocs/iocs.csv                      indicators of compromise
└── screenshots/                       evidence screenshots (shot-NN-*.png)
```

---

## 💡 Lessons learned

1. **Two detection consoles.** Sophos Central has the legacy *Threat Analysis Center → Detections* and the newer **Security Operations → Detections** (Taegis-powered). The second one held all 9 detections; the first was empty.
2. **Live Discover vs Data Lake.** Live endpoint queries are instant, but the process journal stores the path only, not the command line. The Data Lake has full `cmdline` but needs ingestion time.
3. **No alert ≠ no attack.** Encoded PowerShell and the scheduled task were invisible to alerting and only surfaced through hunting.
4. **Correlate across sources.** The Wireshark source IP matched the Event 4625 source IP, so the brute force was confirmed from both network and host evidence.
5. **Save evidence immediately.** The Wireshark capture was analysed live but never saved to disk, so the raw PCAP was lost when Wireshark closed. Screenshots and Event 4625 preserved the finding, but in a real case I'd save the PCAP straight away and record its SHA-256 hash for chain of custody.
6. **Real-world troubleshooting.** Atomic Red Team was quarantined by Sophos (`ATK/AtomicRed-A`), so I rebuilt the attacks as native commands. A misconfigured VirtualBox adapter (NAT instead of Internal Network) was diagnosed and fixed.

---

## 🔗 Connect

- GitHub: [iVanny11-tech](https://github.com/iVanny11-tech)
- LinkedIn: [Ivan Yamoah Boakye](https://www.linkedin.com/in/ivan-yamoah-boakye-70594523a)
- Certifications: [Credly](https://www.credly.com/users/ivan-yamoah-boakye-mr/badges/credly)
