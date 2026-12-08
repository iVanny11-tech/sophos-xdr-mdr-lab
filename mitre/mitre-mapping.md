# MITRE ATT&CK Mapping & Detection Coverage

> Mapped against the current ATT&CK Enterprise matrix. ATT&CK has since split the old *Defense Evasion* tactic into **Stealth** and **Defense Impairment**, and moved *Clear Windows Event Logs* from T1070.001 to **T1685.005** (see `screenshots/shot-mitre-t1070-001.png`).

| Tactic | Technique | Sub-technique | Attack | Sophos alert | Hunt | Data source |
|---|---|---|---|---|---|---|
| Execution | [T1059](https://attack.mitre.org/techniques/T1059/) Command and Scripting Interpreter | [.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/) | 01 | ❌ | ✅ | Data Lake cmdline, Event 4104 |
| Stealth | [T1027](https://attack.mitre.org/techniques/T1027/) Obfuscated Files or Information | [.010 Command Obfuscation](https://attack.mitre.org/techniques/T1027/010/) | 01 | ❌ | ✅ | Data Lake cmdline, Event 4104 |
| Persistence | [T1053](https://attack.mitre.org/techniques/T1053/) Scheduled Task/Job | [.005 Scheduled Task](https://attack.mitre.org/techniques/T1053/005/) | 02 | ❌ | ✅ | osquery `scheduled_tasks` |
| Persistence | [T1547](https://attack.mitre.org/techniques/T1547/) Boot or Logon Autostart Execution | [.001 Registry Run Keys](https://attack.mitre.org/techniques/T1547/001/) | 03 | ✅ ×3 | ✅ | osquery `startup_items` |
| Defense Impairment | [T1685](https://attack.mitre.org/techniques/T1685/) Disable or Modify Tools | [.005 Clear Windows Event Logs](https://attack.mitre.org/techniques/T1685/005/) (formerly T1070.001) | 04 | ✅ ×1 | ✅ | Event 1102 |
| Persistence | [T1136](https://attack.mitre.org/techniques/T1136/) Create Account | [.001 Local Account](https://attack.mitre.org/techniques/T1136/001/) | 05 prep | ✅ ×5 | — | Sophos detection |
| Credential Access | [T1110](https://attack.mitre.org/techniques/T1110/) Brute Force | [.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | 05 | (prep alerted) | ✅ | Event 4625, Wireshark |

## Coverage summary

| Metric | Value |
|---|---|
| Techniques simulated | 5 core (+1 prep) |
| Alerted by Sophos | 3 of 5 core techniques' activity (9 detections) |
| Found only by hunting | 2 (T1059.001/T1027.010, T1053.005) |
| Hunting coverage | 5 / 5 |

**Takeaway:** alerting coverage was 60%; adding hunting brought it to 100%.
