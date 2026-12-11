# Network Traffic Basics — SOC Study Notes

Structured notes from TryHackMe's **Network Traffic Basics** room (SOC Level 1 — Network Traffic Analysis), focusing on network visibility, packet-level attack indicators, enterprise traffic flows, and traffic collection methods.

---

## 1. Purpose of Network Traffic Analysis (NTA)

Logs alone record high-level metadata (IPs, ports, domains, HTTP status codes), not full packet payloads. When alerts require deeper context, analysts inspect network traffic directly.

- **Case Example — DNS Tunneling & C2 Beaconing:**
  - **What DNS/firewall logs show:** Host (`WIN-016` / `192.168.1.16`) sending repeated `QTYPE=A` and `QTYPE=TXT` queries to different subdomains of the same suspicious TLD (`malicious-tld.com`), plus timestamps and destination IP (useful for building a timeline and checking AbuseIPDB/VirusTotal).
  - **What logs miss:** The content inside DNS queries and replies — e.g., Command & Control (C2) instructions or exfiltrated data hidden inside a DNS `TXT` answer record.
- **Core Goals of NTA:**
  - Monitor network performance.
  - Spot network abnormalities (traffic spikes, latency, unusual DNS volume compared to baseline).
  - Inspect suspicious internal/external communications (DNS exfiltration, malicious ZIP downloads over HTTP, lateral movement).
- **SOC Perspective:**
  - Detect suspicious or malicious activity.
  - Reconstruct attack chains during Incident Response (IR).
  - Verify and validate SIEM/IDS alerts.

---

## 2. Observable Traffic Across the TCP/IP Stack & Attack Indicators

Logs typically capture only fragments of packet headers. Full packet analysis exposes every byte across all four TCP/IP layers:

| TCP/IP Layer | What Logs Usually Show | What Full Packet Inspection Reveals |
| :--- | :--- | :--- |
| **Application** | HTTP/proxy headers (method, URI, user-agent, status code) | Full payload (e.g., transferred binary/ZIP file contents) |
| **Transport** | Src/Dst ports, TCP flags (`SYN`, `SYN,ACK`), packet length | **TCP Sequence Numbers** — unexpected jumps reveal **Session Hijacking** |
| **Internet** | Src/Dst IP, TTL | **IP Fragmentation** (`MF` flag, `Offset`, `Len`) used in **IDS evasion** |
| **Link** | Src/Dst MAC addresses | **ARP Poisoning / Spoofing** — conflicting MAC-to-IP bindings & traffic relaying |

### Key Packet-Level Attack Indicators

1. **Application Layer — Payload Inspection (HTTP)**
   - Proxy/web logs show `GET /downloads/suspicious_package.zip` and `200 OK` (`Content-Length: 10485760`), but only full packet capture exposes the actual binary ZIP payload.
2. **Transport Layer — TCP Session Hijacking**
   - **Why firewall logs miss it:** Firewall logs typically omit sequence numbers (`Seq`).
   - **Detection in PCAP:** After a normal 3-way handshake and data exchange (e.g., `Seq=1, Ack=1` → `Ack=1461`), look for a **massive, sudden jump in the TCP Sequence Number** (e.g., `Seq=34567232`) or an injected `[PSH, ACK]` packet from a different source IP (`192.168.99.200`) targeting the active port pair (`51432 → 80`).
3. **Internet Layer — IP Fragmentation Attacks (IDS Evasion)**
   - **Why logs miss it:** Standard logs usually capture only IPs and TTL, not fragment offsets.
   - **Detection in PCAP:** Inspect fragmented IP packets (`[MF]` flag, `Offset`, `Len`). Attackers craft tiny fragments or **overlapping byte offsets** (e.g., `Offset=1480, Len=1480` followed by `Offset=1480, Len=64` overlap, potentially triggering `ICMP Fragment reassembly time exceeded`) to confuse packet reassembly and bypass an IDS.
4. **Link Layer — ARP Poisoning / Spoofing (MitM)**
   - **Why logs miss it:** Logs rarely correlate conflicting Layer-2 MAC announcements across interfaces/time.
   - **Detection in PCAP:** Look for gratuitous or spoofed ARP replies from a rogue host (`192.168.1.200`) claiming both the victim (`192.168.1.10`) and gateway (`192.168.1.1`) resolve to the attacker's MAC (`aa:bb:cc:dd:ee:ff`), followed by victim TCP traffic being relayed through the attacker.

---

## 3. Network Traffic Sources & Flows

### Traffic Sources
- **Intermediary Sources:** Firewalls, switches, web proxies, IDS/IPS, routers, access points, WLCs (and ISP infrastructure). Generate relatively low traffic:
  - Routing protocols: `EIGRP`, `OSPF`, `BGP`
  - Management & logging: `SNMP`, `ICMP` (Ping), `Syslog`
  - Supporting Layer-2/3 protocols: `ARP`, `STP`, `DHCP`
- **Endpoint Sources:** Servers, workstations, IoT devices, printers, lab machines, cloud resources, mobile devices. **Generate the bulk of network bandwidth.**

### Traffic Flows
- **North-South Traffic:** Crosses the perimeter firewall (`LAN ↔ WAN`) via client-server protocols (`HTTPS`, `DNS`, `SSH`, `VPN`, `SMTP`, `RDP`) in two streams: **ingress** (inbound) and **egress** (outbound). Heavily monitored via firewall rules and logging.
- **East-West Traffic:** Stays inside the corporate LAN (including cloud extensions). Often monitored less closely, making it prime territory for **lateral movement** across internal services:
  - Directory, Authentication & Identity Services
  - File Shares & Print Services
  - Router, Switching & Infrastructure Services
  - Application Communication, Backup & Replication, Monitoring & Management

### Enterprise Flow Examples
- **HTTPS with TLS Inspection:** `Host ↔ NGFW (Web Proxy) ↔ Web Server`. The proxy terminates TLS and maintains **two separate TLS sessions** so it can inspect decrypted traffic before forwarding it to the host.
- **External DNS:** `Host → Internal DNS (UDP/53)`. On a cache miss, the internal DNS server queries external DNS via `Router → NGFW` and returns the answer along the same path.
- **SMB with Kerberos:** Before opening an SMB share (`\\FILESERVER\MARKETING`), the host uses its **TGT** to request an **SMB service ticket** from the **KDC (Domain Controller)** via **Kerberos**, then establishes the SMB session with the file server.

---

## 4. How to Observe Network Traffic

Network visibility combines three complementary data sources: **Logs**, **Full Packet Capture**, and **Network Statistics**.

### A. Logs
- First entry point for investigations, though formats vary by vendor (Windows Event Logs, Linux `/var/log/auth.log` in Syslog format, Apache CLF access logs).
- Standardized protocols for forwarding logs to collectors/SIEM: **Syslog** and **SNMP**.
- When logs lack sufficient detail, correlate them with full packet captures and flow metadata.

### B. Full Packet Capture
- **Network TAP:** Physical inline hardware operating at the Link layer (no IP/MAC needed). Copies electrical/optical signals to a monitoring port (IDS/capture box) with virtually zero network delay or performance impact.
- **Port Mirroring (SPAN):** Software configuration on a switch (or virtual switch like VMware vSwitch / cloud services like AWS VPC Traffic Mirroring) that duplicates traffic from source port(s) to a monitoring port.
  ```text
  Switch(config)# monitor session 1 source interface fastEthernet0/1
  Switch(config)# monitor session 1 destination interface fastEthernet0/2
  ```
- **Collection Best Practices:**
  - **Placement:** Position the TAP or configure mirroring directly along the target flow path.
  - **Duration & Storage:** Full packet capture consumes massive storage (~**10.8 TB/day** on a saturated 1 Gbps link; even higher on 10G/40G links).
  - **Mirror vs. TAP:** Physical TAPs incur ~0 performance penalty; port mirroring can degrade switch performance under heavy load.
- **Common Capture & Analysis Tools:** `Wireshark`, `tcpdump`, and NSM/IDS/IPS engines (`Snort`, `Suricata`, `Zeek`).

### C. Network Statistics (Flow Metadata)
- **NetFlow** (developed by Cisco; templated from v9 onward) and **IPFIX** (IETF vendor-neutral successor to NetFlow v9).
- Collects **flow metadata** rather than individual packet payloads: source/destination IPs & ports, IP protocol, ToS, TCP flags, input/output interfaces, byte & packet counters, timestamps, and AS numbers.
- Widely supported natively on NGFWs, IPS, and IDS devices; highly effective for spotting **C2 traffic**, **data exfiltration**, and **lateral movement** at scale without full-PCAP storage overhead.
