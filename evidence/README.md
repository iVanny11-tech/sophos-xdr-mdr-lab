# Evidence

| File | Description |
|---|---|
| `rdp_bruteforce.pcap` | Wireshark capture on Kali `eth1` of the hydra RDP brute force (10.10.10.20 → 10.10.10.10:3389) |

Open in Wireshark with the filter `ip.addr == 10.10.10.20 && tcp.port == 3389`.
