# Threat Hunting Queries

Each hunt follows **Hypothesis → Data source → Query → Expected result → Verdict**.

| Data source | Where | Language |
|---|---|---|
| **Live Discover — endpoint** | Sophos Central → Threat Analysis Center → Live Discover (Endpoint) | osquery SQL (SQLite dialect), instant results |
| **Live Discover — Data Lake** | Same screen, Data Lake mode | Trino SQL on one table: `FROM xdr_data WHERE query_name = '<table>'`, no trailing `;`, Time Period required |
| **Windows event logs** | PowerShell on the host | `Get-WinEvent` |

---

## Hunt 01 — Encoded PowerShell (T1059.001 / T1027.010)

**Hypothesis:** an attacker is running Base64-encoded PowerShell to hide what the command does.

> Primary evidence for this hunt was **Event 4104**. The Data Lake query below is the console-side hunt.
>
> Why the Data Lake: the endpoint `sophos_process_journal` stores the process **path only**, not arguments. `running_processes_windows_sophos` in the Data Lake keeps the full `cmdline`.

**Data Lake (Trino SQL)**
```sql
SELECT meta_hostname, name, cmdline
FROM xdr_data
WHERE query_name = 'running_processes_windows_sophos'
  AND lower(name) LIKE '%powershell%'
  AND (lower(cmdline) LIKE '%-enc%' OR lower(cmdline) LIKE '%-encodedcommand%')
```

| Part | Meaning |
|---|---|
| `FROM xdr_data` | The single Data Lake table |
| `query_name = '…'` | Selects the dataset inside it |
| `lower(cmdline) LIKE '%-enc%'` | Catches `-enc`, `-EncodedCommand`, `-ENC` and other abbreviations |

**Host (decoded content), Event 4104**
```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational'; Id=4104} -MaxEvents 20 |
  Where-Object { $_.Message -match 'LAB T1059' } |
  Format-List TimeCreated, Message
```
Script Block Logging records the **decoded** script, so the obfuscation is undone.

**Verdict:** True positive. Encoded PowerShell executed at 21:59 EST on Dec 2; no Sophos alert, found by hunting.

---

## Hunt 02 — Scheduled task persistence (T1053.005)

**Hypothesis:** an attacker created a scheduled task to run their payload at every logon.

**Live Discover (endpoint osquery)**
```sql
SELECT name, action, path, enabled, state, next_run_time
FROM scheduled_tasks
WHERE action NOT LIKE '%\Windows\%'
  AND action NOT LIKE '%Program Files%'
  AND action != '';
```

| Part | Meaning |
|---|---|
| `scheduled_tasks` | osquery table listing every Windows scheduled task |
| `NOT LIKE '%\Windows\%'` / `Program Files` | Filters out normal system and vendor tasks, so unusual ones stand out |

**Result:** `\LabUpdaterT1053` → `calc.exe`, enabled.

![Schtask hunt](../screenshots/shot-07-livediscover-schtask-hunt.png)

**Verdict:** True positive. Logon-triggered task running a non-standard binary; no Sophos alert, found by hunting.

---

## Hunt 03 — Registry Run key (T1547.001)

**Hypothesis:** an attacker added an autostart entry to the registry.

**Live Discover (endpoint osquery)**
```sql
SELECT name, path, source, username, status
FROM startup_items
WHERE source LIKE '%CurrentVersion\Run%';
```

| Part | Meaning |
|---|---|
| `startup_items` | osquery table covering Run keys and Startup folders |
| `source LIKE '%CurrentVersion\Run%'` | Limits results to Run / RunOnce registry keys |

**Result:** `LabRunKeyT1547` → `calc.exe` under `HKEY_USERS\S-1-5-21-…\Run`, enabled.

![Run key hunt](../screenshots/shot-09-livediscover-runkey-hunt.png)

**Verdict:** True positive. Sophos raised 3 detections, and the hunt confirmed the entry and its payload.

---

## Hunt 04 — Event log clearing (T1685.005, formerly T1070.001)

**Hypothesis:** an attacker cleared logs to cover their tracks.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102} | Format-List TimeCreated, Message
```
Event 1102 is written **after** the clear. Even if an attacker wipes the log, the act of wiping leaves a record.

**Verdict:** True positive. The detection correctly identified deliberate clearing of the Security log.

---

## Hunt 05 — RDP brute force (T1110.001)

**Hypothesis:** someone is guessing passwords over RDP.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
  ForEach-Object {
    $x = [xml]$_.ToXml()
    [pscustomobject]@{
      Time      = $_.TimeCreated
      Account   = ($x.Event.EventData.Data | Where-Object Name -eq 'TargetUserName').'#text'
      SourceIP  = ($x.Event.EventData.Data | Where-Object Name -eq 'IpAddress').'#text'
      LogonType = ($x.Event.EventData.Data | Where-Object Name -eq 'LogonType').'#text'
    }
  } | Group-Object SourceIP, Account | Sort-Object Count -Descending
```

| Part | Meaning |
|---|---|
| `Id=4625` | Failed logon |
| `[xml]$_.ToXml()` | Turns the event into XML so each field can be read |
| `Group-Object SourceIP, Account` | Counts failures per attacker IP and per target account; a high count means brute force |

**Result:** 10 failures for `labvictim` from source **10.10.10.20**: logon type 3, NTLM, status `0xC000006D` / sub-status `0xC000006A` (bad password), two bursts at 21:46:24 and 22:02:46 EST. Matches the Wireshark capture (10.10.10.20 → :3389).

![4625](../screenshots/shot-20-windows-4625-failed-logons.png)

**Verdict:** True positive. The failed-logon burst from a single source matches the network capture.

**Wireshark display filter**
```
ip.addr == 10.10.10.20 && tcp.port == 3389
```
![Wireshark](../screenshots/shot-18-wireshark-rdp-bruteforce-traffic.png)
