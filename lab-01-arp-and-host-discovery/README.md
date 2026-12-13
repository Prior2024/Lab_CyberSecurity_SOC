 Lab 01: ARP Resolution, Host Discovery & Firewall Hardening

 Objective
Verify local network neighbor resolution, discover active lab hosts, identify exposed services/versions, and validate port filtering with host firewall rules.

 Environment (Sanitized)
- **Scanner VM:** Kali Linux (`<KALI_IP>`)
- **Target Lab VM:** Metasploitable (`<TARGET_IP>`)
- **Gateway:** Router (`<GATEWAY_IP>`)
- **Subnet:** `<SUBNET>/24`

 Commands & Flag Breakdown

 1. ARP & Interface Recovery
- `sudo ip link set eth0 down` — Takes network interface `eth0` offline so interface or MAC changes apply cleanly.
- `sudo macchanger -p eth0` — Restores the permanent hardware MAC address (`-p` = permanent MAC).
- `sudo ip link set eth0 up` — Brings interface `eth0` back online.
- `ping -c 3 <GATEWAY_IP>` — Tests reachability to the gateway using 3 ICMP echo requests (`-c 3` = count of 3 packets).
- `ip neigh` — Shows the ARP/neighbor cache and states (`REACHABLE`, `STALE`, `FAILED`).

 2. Host Discovery
- `nmap -sn <SUBNET>/24` — Discovers live hosts on the subnet without port scanning (`-sn` = ping/host discovery only, no port scan).

 3. Port & Service Enumeration
- `sudo nmap -sS <TARGET_IP>` — Runs a TCP SYN half-open scan to check port states (`-sS` = SYN scan; sends `SYN`, checks `SYN/ACK` vs `RST`, avoids full TCP handshake).
- `nmap -sS -sV -p 21,22,23,80,445,3306 <TARGET_IP>` — Scans specific ports and identifies running service names/versions:
  - `-sS` = TCP SYN scan.
  - `-sV` = Service/version detection (probes open ports to identify software and version).
  - `-p 21,22,23,80,445,3306` = Target only this comma-separated port list.

 4. Firewall Blocking & Verification
- `sudo iptables -I INPUT 1 -p tcp --dport <PORT> -j DROP` — Blocks incoming TCP traffic to `<PORT>` at the top of the firewall chain:
  - `-I INPUT 1` = Insert rule at position `1` in the inbound (`INPUT`) chain.
  - `-p tcp` = Match TCP protocol only.
  - `--dport <PORT>` = Match destination port `<PORT>`.
  - `-j DROP` = Silently drop matching packets (no reply sent).
- `nmap -sS -sV -p 21,22,23,80,445,3306 <TARGET_IP>` — Re-scans to confirm blocked ports now show `filtered` instead of `open`.

 Findings & Blue Team Takeaways
- **Neighbor Resolution:** Restoring `eth0` and its permanent MAC fixed a `FAILED` gateway entry to `REACHABLE`.
- **Attack Surface:** Open ports on `<TARGET_IP>` exposed legacy/cleartext services (such as FTP `21`, SSH `22`, Telnet `23`, HTTP `80`, SMB `445`, MySQL `3306`).
- **Defense:** Alert on ARP anomalies, host sweeps (`-sn`), and SYN scans (`-sS`); disable cleartext services, restrict ports with firewall rules, and patch or isolate outdated software.