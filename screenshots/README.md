# Evidence Screenshots

Screenshots follow the naming `shot-NN-description.png` and are cropped to the VM or console window (personal email and account details removed).

| Phase | What the screenshots show |
|---|---|
| Build | Static IPs, ping test, audit policy, 4688 proof, RDP enabled, baseline snapshot |
| Deploy | Sophos services running, device online in Central, first Live Discover query |
| Attack | Each of the 5 attack commands executing |
| Hunt | Live Discover / Data Lake results, Event 4104 / 1102 / 4625 |
| Detect & triage | Security Operations → Detections list, detection details, resolved as True Positive |
| Network | Wireshark capture of 10.10.10.20 → 10.10.10.10:3389 |
| MITRE | ATT&CK technique pages for each technique |

## Full index (51 screenshots)

| File | Shows |
|---|---|
| [`shot-01-vms-powered-off.png`](shot-01-vms-powered-off.png) | 01 vms powered off |
| [`shot-02-kali-ram.png`](shot-02-kali-ram.png) | 02 kali ram |
| [`shot-02-sophos-health-and-atomicred-detection.png`](shot-02-sophos-health-and-atomicred-detection.png) | 02 sophos health and atomicred detection |
| [`shot-02-windows-ram.png`](shot-02-windows-ram.png) | 02 windows ram |
| [`shot-03-attack01-encoded-ps-executed.png`](shot-03-attack01-encoded-ps-executed.png) | 03 attack01 encoded ps executed |
| [`shot-03-windows-adapter2.png`](shot-03-windows-adapter2.png) | 03 windows adapter2 |
| [`shot-04-kali-adapter2.png`](shot-04-kali-adapter2.png) | 04 kali adapter2 |
| [`shot-04-live-discover-encoded-ps-hunt.png`](shot-04-live-discover-encoded-ps-hunt.png) | 04 live discover encoded ps hunt |
| [`shot-06-attack02-schtask-created.png`](shot-06-attack02-schtask-created.png) | 06 attack02 schtask created |
| [`shot-06-sophos-blocks-art-download.png`](shot-06-sophos-blocks-art-download.png) | 06 sophos blocks art download |
| [`shot-07-livediscover-schtask-hunt.png`](shot-07-livediscover-schtask-hunt.png) | 07 livediscover schtask hunt |
| [`shot-08-kali-static-ip.png`](shot-08-kali-static-ip.png) | 08 kali static ip |
| [`shot-08-mal-generic-cleanup-details.png`](shot-08-mal-generic-cleanup-details.png) | 08 mal generic cleanup details |
| [`shot-09-livediscover-runkey-hunt.png`](shot-09-livediscover-runkey-hunt.png) | 09 livediscover runkey hunt |
| [`shot-09-ping-kali-to-windows.png`](shot-09-ping-kali-to-windows.png) | 09 ping kali to windows |
| [`shot-10-attack04-clearlog-cli.png`](shot-10-attack04-clearlog-cli.png) | 10 attack04 clearlog cli |
| [`shot-10-attack04-clearlog.png`](shot-10-attack04-clearlog.png) | 10 attack04 clearlog |
| [`shot-11-4688-cmdline.png`](shot-11-4688-cmdline.png) | 11 4688 cmdline |
| [`shot-11c-sysmon-events.png`](shot-11c-sysmon-events.png) | 11c sysmon events |
| [`shot-12-rdp-enabled.png`](shot-12-rdp-enabled.png) | 12 rdp enabled |
| [`shot-12b-nmap-rdp-open.png`](shot-12b-nmap-rdp-open.png) | 12b nmap rdp open |
| [`shot-13-attack05-rdp-enabled.png`](shot-13-attack05-rdp-enabled.png) | 13 attack05 rdp enabled |
| [`shot-13-pre-attack-snapshot.png`](shot-13-pre-attack-snapshot.png) | 13 pre attack snapshot |
| [`shot-14-vbox-win-adapter2.png`](shot-14-vbox-win-adapter2.png) | 14 vbox win adapter2 |
| [`shot-14-windows-10.10.10.10-connected.png`](shot-14-windows-10.10.10.10-connected.png) | 14 windows 10.10.10.10 connected |
| [`shot-14-windows-ethernet2-10.10.10.10.png`](shot-14-windows-ethernet2-10.10.10.10.png) | 14 windows ethernet2 10.10.10.10 |
| [`shot-14-windows-internal-ip-fixed.png`](shot-14-windows-internal-ip-fixed.png) | 14 windows internal ip fixed |
| [`shot-15-agent-installed.png`](shot-15-agent-installed.png) | 15 agent installed |
| [`shot-15-kali-internal-ip-eth1.png`](shot-15-kali-internal-ip-eth1.png) | 15 kali internal ip eth1 |
| [`shot-15-kali-rdp-open.png`](shot-15-kali-rdp-open.png) | 15 kali rdp open |
| [`shot-16-device-online.png`](shot-16-device-online.png) | 16 device online |
| [`shot-16-wireshark-capturing-eth1.png`](shot-16-wireshark-capturing-eth1.png) | 16 wireshark capturing eth1 |
| [`shot-16b-device-details.png`](shot-16b-device-details.png) | 16b device details |
| [`shot-17-first-live-discover.png`](shot-17-first-live-discover.png) | 17 first live discover |
| [`shot-17-hydra-rdp-cracked.png`](shot-17-hydra-rdp-cracked.png) | 17 hydra rdp cracked |
| [`shot-18-wireshark-rdp-bruteforce-traffic.png`](shot-18-wireshark-rdp-bruteforce-traffic.png) | 18 wireshark rdp bruteforce traffic |
| [`shot-19-sophos-secops-detections.png`](shot-19-sophos-secops-detections.png) | 19 sophos secops detections |
| [`shot-19a-detection-logclear.png`](shot-19a-detection-logclear.png) | 19a detection logclear |
| [`shot-19b-detection-runkey.png`](shot-19b-detection-runkey.png) | 19b detection runkey |
| [`shot-19b2-detection-runkey-resolved.png`](shot-19b2-detection-runkey-resolved.png) | 19b2 detection runkey resolved |
| [`shot-19c-detection-useradd.png`](shot-19c-detection-useradd.png) | 19c detection useradd |
| [`shot-19c2-detection-useradd-resolved.png`](shot-19c2-detection-useradd-resolved.png) | 19c2 detection useradd resolved |
| [`shot-19d-detection-rdpgroup.png`](shot-19d-detection-rdpgroup.png) | 19d detection rdpgroup |
| [`shot-19d2-detection-rdpgroup-resolved.png`](shot-19d2-detection-rdpgroup-resolved.png) | 19d2 detection rdpgroup resolved |
| [`shot-19e-all-detections-resolved.png`](shot-19e-all-detections-resolved.png) | 19e all detections resolved |
| [`shot-20-windows-4625-failed-logons.png`](shot-20-windows-4625-failed-logons.png) | 20 windows 4625 failed logons |
| [`shot-mitre-t1027-010-command-obfuscation.png`](shot-mitre-t1027-010-command-obfuscation.png) | mitre t1027 010 command obfuscation |
| [`shot-mitre-t1027-010-procedures.png`](shot-mitre-t1027-010-procedures.png) | mitre t1027 010 procedures |
| [`shot-mitre-t1059-001-detection.png`](shot-mitre-t1059-001-detection.png) | mitre t1059 001 detection |
| [`shot-mitre-t1070-001-procedures.png`](shot-mitre-t1070-001-procedures.png) | mitre t1070 001 procedures |
| [`shot-mitre-t1070-001.png`](shot-mitre-t1070-001.png) | mitre t1070 001 |

> The Sophos tenant ID in `shot-08-mal-generic-cleanup-details.png` is redacted.
