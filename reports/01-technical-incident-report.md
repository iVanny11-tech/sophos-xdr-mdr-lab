# Incident Investigation Report — Sophos XDR Home Lab

> ⚠️ **Authorized lab simulation.** All activity was performed in an isolated home lab (VirtualBox Internal Network) against systems I own. No production systems were involved.

## 1. Case header

| Field | Detail |
|---|---|
| **Case ID** | LAB-SXDR-2026-001 |
| **Report type** | MDR Investigation — Technical |
| **Severity** | 🔴 High |
| **Status** | Closed — True Positive (simulated) |
| **Analyst** | Ivan Yamoah Boakye — Threat Analyst (Lab) |
| **Platform** | Sophos Central — Intercept X Advanced with XDR |
| **Affected host** | `DESKTOP-TRF9U79` (Windows 11 ARM64) — 10.10.10.10 — local user `ivan` |
| **Attacker source** | Kali Linux — 10.10.10.20 (internal segment) |
| **Compromised account** | `labvictim` (local, member of Remote Desktop Users) |
| **Activity window** | 2026-12-02 21:59 EST → 2026-12-03 22:03 EST |
| **MITRE tactics** | Execution · Stealth · Persistence · Defense Impairment · Credential Access |
| **Techniques** | T1059.001 · T1027.010 · T1053.005 · T1547.001 · T1685.005 · T1110 |
| **Evidence sources** | Sophos Security Operations Detections · Live Discover (osquery) · XDR Data Lake · Windows Event Logs (4104, 1102, 4625, 4688) · Sysmon · Wireshark (live capture) |

**Why High severity:** a valid account was brute-forced over RDP, two persistence mechanisms were installed, and the Security log was wiped. Together that describes an intruder who got in, planned to stay, and tried to hide. Severity is rated on impact, not alert count.

---

## 2. Executive summary

Between 2 and 3 December 2026, the endpoint `DESKTOP-TRF9U79` was subjected to a simulated intrusion covering five attacker techniques. Sophos XDR raised **9 detections** across three of them: Run key persistence, Security log clearing, and the account preparation for an RDP brute-force attack. The remaining two, **obfuscated (encoded) PowerShell** and **scheduled-task persistence**, generated **no alert** and were found only through proactive threat hunting with Live Discover and Windows event logs.

All five activities were confirmed as **true positives**. The RDP brute force succeeded in recovering the password of the local account `labvictim`, confirmed by both network (Wireshark) and host (Event 4625) evidence. Recommended actions include disabling the compromised account, removing persistence, restricting RDP, and adding custom detections for the two uncovered techniques.

Full management version: [02-executive-summary.md](02-executive-summary.md)

---

## 3. Detection & triage

Detections were reviewed in **Sophos Central → Security Operations → Detections**. The legacy *Threat Analysis Center* detection view showed **no results** for the same activity, an important lesson in knowing where your platform surfaces alerts.

| Detection (summary) | Count | Related attack | Verdict |
|---|---|---|---|
| Windows Security Event Log Cleared | 1 | 04 — T1685.005 | **True positive.** The detection correctly identified deliberate clearing of the Security log. |
| Registry Run key persistence | 3 | 03 — T1547.001 | **True positive.** The detection correctly identified a new autostart entry launching `calc.exe`. |
| Local account creation / group modification (`net user`, `net localgroup`) | 5 | 05 prep — T1136.001 / T1098 | **True positive.** The detection correctly identified a new local account being added to Remote Desktop Users. |
| — (no alert) | 0 | 01 — T1059.001 / T1027.010 | **True positive (missed).** Encoded PowerShell ran without an alert; confirmed by hunting. |
| — (no alert) | 0 | 02 — T1053.005 | **True positive (missed).** Malicious scheduled task created without an alert; confirmed by hunting. |

All 9 detections were resolved in the console with a per-detection reason, and duplicates were bulk-resolved.

![Detections](../screenshots/shot-19-sophos-secops-detections.png)

![Resolve](../screenshots/shot-19b2-detection-runkey-resolved.png)

---

## 4. Investigation timeline

All times EST (UTC-5), taken from command output, Sophos detections, Windows Event Viewer and Kali.

| Time (EST) | Event | Evidence |
|---|---|---|
| 2026-11-03 | Sophos XDR trial started; endpoint agent installed on `DESKTOP-TRF9U79` | shot-15 |
| 2026-11-06 | Audit policy, command-line logging and Script Block Logging enabled; Sysmon (ARM64) installed; RDP enabled; baseline snapshot | shot-11, shot-11c, shot-12, shot-13 |
| 2026-11-28 → 29 | Atomic Red Team download quarantined by Sophos (`ATK/AtomicRed-A`, `Mal/Generic-S`), so attacks were rebuilt as native commands | shot-02, shot-06, shot-08 |
| **2026-12-02 21:59:42** | **Attack 01:** `powershell.exe -NoProfile -EncodedCommand …` executed | shot-03 |
| 2026-12-02 22:01:48 | Attack 01 window closes; **Attack 02:** scheduled task `LabUpdaterT1053` created | shot-03, shot-06 |
| **2026-12-02 23:40:33** | **Attack 03:** Run key `LabRunKeyT1547` → `calc.exe`; 3 Sophos detections | shot-19b |
| **2026-12-03 00:01:54** | **Attack 04:** `wevtutil cl Security`; Sophos "Windows Security Event Log Cleared" | shot-10, shot-19a |
| 2026-12-03 19:14:18 | `labvictim` created and added to Remote Desktop Users; 5 Sophos detections | shot-13, shot-19c, shot-19d |
| 2026-12-03 ~20:00 | Kali can't reach 10.10.10.10. Root cause: Windows Adapter 2 attached to NAT. Fixed to Internal Network `SOC-Lab-Internal` | shot-14 |
| 2026-12-03 21:37 | Recon: `nmap -Pn -p 3389 10.10.10.10` → 3389/tcp open | shot-15 |
| 2026-12-03 21:44 | Wireshark capture started on Kali `eth1` | shot-16 |
| **2026-12-03 21:46:23 → 21:46:27** | **Attack 05:** hydra RDP brute force; password for `labvictim` recovered in 4 s | shot-17 |
| 2026-12-03 21:46:24 / 22:02:46 | 10 × Event 4625 from 10.10.10.20 (two bursts of 5) | shot-20 |
| 2026-12-03 22:03 | Brute-force traffic visible in Wireshark (10.10.10.20 ↔ 10.10.10.10:3389) | shot-18 |
| 2026-12-03 (after) | All detections triaged and resolved as True Positive | shot-19b2 → shot-19e |

---

## 5. Threat hunting

Each hunt follows **hypothesis → data source → query → result**. Full queries with explanations: [`hunts/hunt-queries.md`](../hunts/hunt-queries.md)

| # | Hypothesis | Data source | Result |
|---|---|---|---|
| 01 | "An attacker is running obfuscated PowerShell to hide intent." | Event 4104 (Script Block Logging) · Data Lake `running_processes_windows_sophos` query prepared | ✅ 4104 shows the decoded script block; Data Lake query written for command-line hunting |
| 02 | "An attacker created a scheduled task to survive reboot/logon." | Live Discover · osquery `scheduled_tasks` | ✅ `LabUpdaterT1053` → `calc.exe`, trigger at logon |
| 03 | "An attacker added an autostart registry entry." | Live Discover · osquery `startup_items` | ✅ `LabRunKeyT1547` → `calc.exe` in HKCU Run |
| 04 | "An attacker cleared logs to cover their tracks." | Security log Event 1102 | ✅ 1102 "The audit log was cleared" |
| 05 | "Someone is guessing passwords over RDP." | Security log Event 4625 · Wireshark | ✅ 10 × 4625 from 10.10.10.20, logon type 3, NTLM, status 0xC000006D / 0xC000006A (bad password) |

**Hunting mechanics learned**

| Tool | Strength | Limitation |
|---|---|---|
| Live Discover (endpoint) | Instant, queries the live device | `sophos_process_journal` stores the process **path only**, no command line |
| XDR Data Lake | Full `cmdline`, historical, cross-device | Ingestion lag; needs Data Lake uploads **on** and a Time Period set |
| Windows event logs | Ground truth on the host | Can be cleared by the attacker (Attack 04) |

---

## 6. MITRE ATT&CK mapping

| Tactic | Technique | Sub-technique | Attack |
|---|---|---|---|
| Execution | T1059 Command and Scripting Interpreter | T1059.001 PowerShell | 01 |
| Stealth | T1027 Obfuscated Files or Information | T1027.010 Command Obfuscation | 01 |
| Persistence / Execution | T1053 Scheduled Task/Job | T1053.005 Scheduled Task | 02 |
| Persistence | T1547 Boot or Logon Autostart Execution | T1547.001 Registry Run Keys / Startup Folder | 03 |
| Defense Impairment | T1685 Disable or Modify Tools | T1685.005 Clear Windows Event Logs (formerly T1070.001) | 04 |
| Persistence | T1136 Create Account | T1136.001 Local Account | 05 prep |
| Credential Access | T1110 Brute Force | T1110.001 Password Guessing | 05 |
| Lateral Movement | T1021 Remote Services | T1021.001 Remote Desktop Protocol | 05 (target service) |

Coverage analysis: [`mitre/mitre-mapping.md`](../mitre/mitre-mapping.md)

---

## 7. Network analysis

**Capture:** Wireshark on Kali `eth1` (internal segment), analysed live. The capture wasn't saved to disk; the evidence is preserved in screenshot `shot-18` and corroborated by Event 4625 (see §11).

| Item | Value |
|---|---|
| Display filter | `ip.addr == 10.10.10.20 && tcp.port == 3389` |
| Source → destination | 10.10.10.20 → 10.10.10.10 : 3389/TCP |
| Pattern | Many short TCP + TLSv1.3 sessions to 3389 in quick succession, each torn down with `RST`, which is the signature of automated guessing |

![Wireshark](../screenshots/shot-18-wireshark-rdp-bruteforce-traffic.png)

**Correlation (network ↔ host)**

| Network evidence | Host evidence | Conclusion |
|---|---|---|
| Burst of sessions from 10.10.10.20 to port 3389 | 10 × Event 4625, Source Network Address = 10.10.10.20, account `labvictim`, logon type 3 | Same source, same target, same window, so the brute force is confirmed |

![4625](../screenshots/shot-20-windows-4625-failed-logons.png)

---

## 8. Indicators of compromise

Machine-readable list: [`iocs/iocs.csv`](../iocs/iocs.csv)

| Type | Value | Context |
|---|---|---|
| IP address | 10.10.10.20 | Brute-force source (Kali) |
| Account | `labvictim` | Brute-forced local account |
| Scheduled task | `\LabUpdaterT1053` | Persistence, logon trigger, runs `calc.exe` |
| Registry value | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\LabRunKeyT1547` | Persistence, runs `calc.exe` |
| Command line | `powershell.exe -EncodedCommand <base64>` | Obfuscated execution |
| Command line | `wevtutil cl Security` | Log clearing |
| Event ID | 1102 | Security log cleared |
| Event ID | 4625 ×10 | Failed logons from 10.10.10.20 |
| Tool | `hydra` (rdp module) | Brute-force tool on attacker host |
| Wordlist | `pw.txt` (5 entries) | password, 123456, admin, Welcome1, P@ssw0rd123! |

---

## 9. Detection gaps

| Gap | Why it matters | Proposed fix |
|---|---|---|
| Encoded PowerShell (01) not alerted | Encoding is a top technique for hiding malicious commands | Custom detection on `cmdline` containing `-enc` / `-EncodedCommand`; review 4104 script blocks |
| Scheduled task creation (02) not alerted | Scheduled tasks are one of the most common persistence methods | Scheduled hunt on new tasks with `onlogon` triggers or actions outside `C:\Windows\` / `C:\Program Files\` |
| Alerts split across two consoles | Analyst could wrongly conclude "no detection" | Use Security Operations → Detections as the primary queue |

*Note:* benign payloads (`calc.exe`, `Write-Host`) were used, so some missed alerts may reflect low-risk behaviour scoring rather than a blind spot. A real payload would likely score higher. Hunting still had to close the gap.

---

## 10. Response & recommendations

**Containment and eradication (what I would do on a live case)**

| Step | Action | Sophos / Windows method |
|---|---|---|
| 1 | Isolate the host | Sophos Central → Device → **Isolate** |
| 2 | Disable the compromised account | `net user labvictim /active:no` |
| 3 | Remove persistence | `schtasks /delete /tn LabUpdaterT1053 /f` · `reg delete HKCU\…\Run /v LabRunKeyT1547 /f` |
| 4 | Block the attacker IP | Host firewall / perimeter rule for 10.10.10.20 |
| 5 | Recover | Restore the clean snapshot (`01-sophos-baseline`) and rotate credentials |

**Hardening**

- Restrict RDP: Network Level Authentication, VPN or allow-listed source IPs only.
- Account lockout policy (for example 5 failed attempts / 15 minutes) to stop password guessing.
- Forward logs off-host (SIEM / Data Lake) so a local log clear doesn't destroy evidence.
- Keep PowerShell Script Block Logging (4104) and command-line auditing (4688) enabled.
- Add custom detections for the two gaps in §9.

---

## 11. Lessons learned

| # | Lesson |
|---|---|
| 1 | **Know your console.** Sophos has two detection views; the new Security Operations queue held every alert. |
| 2 | **Live Discover ≠ Data Lake.** Pick the data source that holds the field you need (command line lives in the Data Lake). |
| 3 | **Alerts are not the whole story.** 2 of 5 techniques were found only by hunting. |
| 4 | **Correlate.** Network and host evidence together turn a suspicion into a confirmed finding. |
| 5 | **EDR fights back.** Sophos quarantined Atomic Red Team (`ATK/AtomicRed-A`), so I re-created the techniques with native commands, which mirrors living-off-the-land attackers. |
| 6 | **Save evidence immediately.** The PCAP was analysed live but never saved, so the raw file was lost. Next time: *File → Save As* straight after capture, then `sha256sum` it for chain of custody. |
| 7 | **Troubleshoot the lab like production.** A VirtualBox adapter on NAT instead of Internal Network broke VM-to-VM traffic; fixing it took methodical layer-by-layer checks. |
