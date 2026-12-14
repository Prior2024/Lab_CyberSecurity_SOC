# Lab 02: Wireshark Traffic Capture & Display Filters

## Objective
Capture live network traffic on a Kali Linux monitoring interface (`eth0`), isolate core network protocols using Wireshark display filters, and inspect packet headers and payloads to distinguish normal host activity from reconnaissance patterns.

## Lab Environment
- **Monitoring Host:** Kali Linux VM (`eth0` interface, Bridged mode)
- **Tools Used:** Wireshark, `ping`, `dig`, `nmap`
- **Network Addresses (Sanitized):**
  - Monitoring Host: `<KALI_IP>` (e.g., `192.168.1.x`)
  - Default Gateway / DNS Resolver: `<GATEWAY_IP>` (e.g., `192.168.1.1`)

---

## Step-by-Step Analysis

### 1. ICMP Echo Traffic Verification
- **Traffic Generated:**
  ```bash
  ping -c 4 <GATEWAY_IP>