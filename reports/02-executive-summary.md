# Executive Summary — Case LAB-SXDR-2026-001

> ⚠️ Authorized lab simulation in an isolated environment.

**Prepared by:** Ivan Yamoah Boakye, Threat Analyst (Lab) · **Date:** December 2026 · **Severity:** 🔴 High · **Status:** Closed

## What happened
A simulated attacker targeted one Windows computer. They ran hidden commands, set up two ways to restart automatically, erased the security log to cover their tracks, and guessed the password of a user account over Remote Desktop until it worked.

## What we found

| | |
|---|---|
| Attack techniques tested | **5** |
| Caught automatically by Sophos | **3** (9 alerts) |
| Caught only by analyst hunting | **2** |
| Accounts compromised | **1** (`labvictim`) |
| Data loss | None (lab system, benign payloads) |

## Business impact (if this were real)
- An outsider would have **working credentials** and remote access to the machine.
- **Persistence** means they would return after a reboot.
- **Cleared logs** would slow any investigation.

## What we recommend

| Priority | Action | Effort |
|---|---|---|
| 🔴 Now | Disable the compromised account and remove the persistence | Low |
| 🔴 Now | Restrict Remote Desktop to VPN / approved IPs and enable account lockout | Low |
| 🟠 Soon | Add custom detections for hidden PowerShell and new scheduled tasks | Medium |
| 🟡 Ongoing | Send logs to a central store so they can't be erased locally | Medium |

## Bottom line
Sophos XDR caught most of the activity, but **two of five techniques were only found because an analyst went looking**. Proactive threat hunting, not alerts alone, is what closed the case.
