# Lab Setup

## 1. Virtual machines

| VM | OS | Role | Internal IP |
|---|---|---|---|
| `Windows11-Victim` (hostname `DESKTOP-TRF9U79`) | Windows 11 on ARM | Victim, Sophos agent | 10.10.10.10/24 |
| `KALI` | Kali Linux | Attacker, Wireshark | 10.10.10.20/24 |

Host: Apple Silicon Mac, VirtualBox.

## 2. Network design (dual adapter)

| Adapter | Attached to | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet, so the Sophos agent can reach Sophos Central |
| Adapter 2 | Internal Network **`SOC-Lab-Internal`** | Isolated VM-to-VM attack segment (no DHCP, no gateway) |

> A single VirtualBox *NAT Network* was tried first and didn't give reliable VM-to-VM traffic, so I moved to this design.

### Troubleshooting log: VMs couldn't see each other
| Symptom | Root cause | Fix |
|---|---|---|
| Windows internal adapter showed "Media disconnected"; Kali ping/nmap to 10.10.10.10 failed | Windows VM **Adapter 2 was attached to NAT**, not the Internal Network | Set Adapter 2 → Internal Network `SOC-Lab-Internal` (exact name match with Kali), reboot |
| After reboot, a new adapter `Ethernet 2` appeared; 10.10.10.10 marked *Invalid/Duplicate* | Duplicate Address Detection on the new interface | Set the static IP on `Ethernet 2` and disabled DAD (`DadTransmits 0`) |

### Static IP commands

**Windows (PowerShell as Administrator)**
```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select InterfaceAlias, IPAddress     # find the internal adapter (169.254.x.x)
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.10.10 -PrefixLength 24
New-NetFirewallRule -DisplayName "LAB - Allow ICMPv4 ping" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

**Kali**
```bash
sudo nmcli con add type ethernet ifname eth1 con-name soc-lab ipv4.method manual ipv4.addresses 10.10.10.20/24
sudo nmcli con up soc-lab
ping -c 4 10.10.10.10
```

## 3. Windows logging (before any attack)

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v EnableScriptBlockLogging /t REG_DWORD /d 1 /f
wevtutil sl Security /ms:209715200
```

| Setting | Event it produces | Why it matters |
|---|---|---|
| Process Creation + command line | 4688 | Shows *what* ran and with which arguments |
| Logon success/failure | 4624 / 4625 | Brute-force detection (Attack 05) |
| Script Block Logging | 4104 | Records **decoded** PowerShell, which defeats `-EncodedCommand` (Attack 01) |
| Security log 200 MB | — | Prevents evidence being rolled over |

### Sysmon (extra endpoint telemetry)
Installed Microsoft Sysinternals **Sysmon (ARM64 build, `Sysmon64a.exe`)** with the SwiftOnSecurity community config:
```powershell
.\Sysmon64a.exe -accepteula -i sysmonconfig-export.xml
Get-Service Sysmon* | Select Name, Status          # Sysmon64a = Running
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 | Select TimeCreated, Id, Message
```
| Part | Meaning |
|---|---|
| `Sysmon64a.exe` | The **ARM64** binary; the x64 `Sysmon64.exe` doesn't belong on an ARM VM |
| `-accepteula -i <config>` | Accept the licence and install the service with the ruleset |
| Event 1 / 3 / 22 | Process create / network connection / DNS query |

![Sysmon running](../screenshots/shot-11c-sysmon-events.png)

## 4. RDP (target service for Attack 05)

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

## 5. Sophos deployment

![Agent installed](../screenshots/shot-15-agent-installed.png)

1. Sophos Central account → **Intercept X Advanced with XDR** 30-day trial (started 2026-11-03).
2. Installed the **Complete Windows Installer** (`SophosSetup.exe`) on the victim (ARM64 supported).
3. Verified the agent:
```powershell
Get-Service *Sophos* | Select Name, Status
```
4. Confirmed in Central: Devices → Computers → `DESKTOP-TRF9U79` online, health score 100.
5. Confirmed Live Discover works:
```sql
SELECT * FROM osquery_info;
```
6. Turned **Data Lake uploads ON** (needed for command-line hunting).

## 6. Snapshot

Both VMs powered off → snapshot **`01-sophos-baseline`**: Sophos agent installed, static IPs, ping allowed, audit and script block logging on, RDP on.

## 7. Atomic Red Team: why it was dropped

Sophos quarantined the Atomic Red Team toolkit on download (**`ATK/AtomicRed-A`** and **`Mal/Generic-S`** on `C:\AtomicRedTeam\master.zip`, "Access to the path … is denied").

![Sophos blocks ART](../screenshots/shot-06-sophos-blocks-art-download.png) Rather than weaken protection, I re-created each technique with **native Windows and Kali commands**. That's cleaner, needs nothing installed, and mirrors real "living off the land" attackers.
