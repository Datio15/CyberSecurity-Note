# Wireshark — SOC Packet Analysis Cheat Sheet

Comprehensive study notes and practical display filters compiled from TryHackMe's **Wireshark** series (**Wireshark: The Basics**, **Wireshark: Packet Operations**, and **Wireshark: Traffic Analysis**) for Blue Team / SOC Tier-1 investigations.

---

## Table of Contents

- [1. Interface, Dissection & Navigation (The Basics)](#1-interface-dissection--navigation-the-basics)
- [2. Statistics & Overview Triage](#2-statistics--overview-triage)
- [3. Display Filters & Operators (Packet Operations)](#3-display-filters--operators-packet-operations)
- [4. Traffic Analysis & Threat Hunting Playbook](#4-traffic-analysis--threat-hunting-playbook)
  - [4.1 Nmap Scan Detection](#41-nmap-scan-detection)
  - [4.2 ARP Poisoning & Man-in-the-Middle (MitM)](#42-arp-poisoning--man-in-the-middle-mitm)
  - [4.3 Identifying Hosts & Users (DHCP, NBNS, Kerberos)](#43-identifying-hosts--users-dhcp-nbns-kerberos)
  - [4.4 Tunneling & Exfiltration (DNS, ICMP)](#44-tunneling--exfiltration-dns-icmp)
  - [4.5 Cleartext Protocol Analysis (FTP, HTTP)](#45-cleartext-protocol-analysis-ftp-http)
  - [4.6 Encrypted Traffic Inspection (TLS / HTTPS)](#46-encrypted-traffic-inspection-tls--https)
- [5. Built-in SOC Productivity Tools](#5-built-in-soc-productivity-tools)

---

## 1. Interface, Dissection & Navigation (The Basics)

### Three Main Panes
1. **Packet List Pane (Top):** Summary of each packet (No., Time, Source, Destination, Protocol, Length, Info).
2. **Packet Details Pane (Middle):** Layer-by-layer protocol dissection following the OSI / TCP-IP stack:
   - `Frame` (Physical / capture metadata, timestamps, comments)
   - `Ethernet II` (Link layer — Src/Dst MAC addresses)
   - `Internet Protocol Version 4/6` (Network layer — Src/Dst IP, TTL, Fragment flags/offset)
   - `Transmission Control Protocol / UDP` (Transport layer — Ports, Flags, Seq/Ack, Window size)
   - Application Layer (`HTTP`, `DNS`, `FTP`, `TLS`, etc.)
3. **Packet Bytes Pane (Bottom):** Raw hex and ASCII representation of the selected packet/field.

### Capture Filters vs. Display Filters
| Feature | Capture Filter | Display Filter |
| :--- | :--- | :--- |
| **When applied** | Before/during live packet capture | After capture (on already recorded PCAP/PCAPNG) |
| **Syntax** | BPF (`host 10.10.1.5`, `port 80`) | Wireshark display syntax (`ip.addr == 10.10.1.5`) |
| **Data loss** | Drops non-matching packets permanently | Only hides packets from view; full capture remains intact |

### Essential Navigation & Triage Shortcuts
- **Go to Packet (`Ctrl + G`):** Jump directly to a specific packet number.
- **Find Packet (`Ctrl + F`):** Search inside *Packet List*, *Packet Details*, or *Packet Bytes* using String, Hex value, or Regular Expression.
- **Right-click → `Apply as Filter`:** Quickly build filters from any field in Packet Details (`Selected`, `Not Selected`, `... and Selected`, `... or Selected`).
- **Right-click → `Follow` (`TCP Stream` / `UDP Stream` / `HTTP Stream`):** Reconstructs the full human-readable conversation between endpoints.
- **Packet Comments & Coloring Rules:** Inspect existing analyst notes (`pkt_comment`) or mark/color suspicious packets during triage.
- **Expert Info (`Analyze → Expert Info`):** Automatically highlights errors, warnings, and protocol anomalies (e.g., retransmissions, duplicate IPs, malformed packets).
- **Export Objects (`File → Export Objects`):** Extract transferred files (binaries, scripts, documents, images) over protocols such as `HTTP`, `SMB`, `IMF`, or `TFTP`.

---

## 2. Statistics & Overview Triage

Before diving into individual packets on a large PCAP, inspect high-level baselines via the **`Statistics`** menu:

- **`Capture File Properties` (`Summary`):** Capture duration, total packet count, file hash, capture comments, average packet rate/size.
- **`Resolved Addresses`:** Maps IPs to hostnames/MACs/vendors — useful for spotting unfamiliar external domains or rogue devices.
- **`Protocol Hierarchy`:** Percentage breakdown of all protocols; helps catch unexpected protocols (e.g., IRC, Tor, weird tunneling traffic) quickly.
- **`Conversations` / `Endpoints`:** Shows traffic volume (packets & bytes) per IP/TCP/UDP pair or single host — ideal for spotting top talkers, port scans, or data exfiltration spikes.
- **`IPv4 Statistics` / `DNS` / `HTTP`:** Quick distribution of destinations, status codes, and DNS query types.

---

## 3. Display Filters & Operators (Packet Operations)

### Comparison & Logical Operators
| Operator | Alternative | Example | Purpose |
| :--- | :--- | :--- | :--- |
| `==` | `eq` | `ip.addr == 192.168.1.10` | Exact match |
| `!=` | `ne` | `tcp.port != 443` | Exclude match |
| `>` / `>=` | `gt` / `ge` | `ip.ttl <= 10` | Numeric comparison |
| `&&` | `and` | `http.request.method == "GET" && tcp.port == 80` | Both conditions true |
| `\|\|` | `or` | `dns \|\| http` | Either condition true |
| `!` | `not` | `!(tcp.srcport == 80)` | Negate condition (always wrap in parentheses) |
| `contains` | — | `http.server contains "IIS"` | Substring / byte sequence search (case-sensitive for strings) |
| `matches` | `~` | `http.host matches "(?i)login\|admin"` | PCRE Regular Expression match |
| `in` | — | `tcp.port in {3333 4444 9999}` | Set or range membership (`{80..90}`) |

### Common Protocol Filter Reference
```text
# Network (IP)
ip.src == 10.10.1.5
ip.dst == 10.10.1.5
ip.addr == 10.10.1.0/24
ip.ttl <= 10

# Transport (TCP / UDP)
tcp.port == 4444
tcp.srcport != 80
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.reset == 1
udp.port in {53 67 68 123}

# Application (HTTP / DNS)
http.request.method == "GET"
http.request.method == "POST"
http.response.code == 200
http.user_agent contains "curl"
dns.qry.type == 1                 # A record
dns.qry.type == 16                # TXT record
dns.flags.response == 1           # DNS responses only
```

---

## 4. Traffic Analysis & Threat Hunting Playbook

### 4.1 Nmap Scan Detection
Nmap leaves distinct signatures depending on the scan technique:

| Scan Type | Behavior | Wireshark Display Filter |
| :--- | :--- | :--- |
| **TCP Connect (`-sT`)** | Completes full 3-way handshake (`SYN → SYN,ACK → ACK → RST,ACK`); typically uses larger window size (`> 1024`). | `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size > 1024` |
| **TCP SYN Stealth (`-sS`)** | Sends `SYN`, receives `SYN,ACK` (open) or `RST,ACK` (closed), immediately sends `RST` without completing handshake; often `window_size <= 1024`. | `tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size <= 1024` |
| **UDP Scan (`-sU`)** | Closed UDP ports trigger ICMP `Destination Unreachable (Port Unreachable)` (`Type 3, Code 3`). | `icmp.type == 3 && icmp.code == 3` |

### 4.2 ARP Poisoning & Man-in-the-Middle (MitM)
Attackers spoof ARP replies to associate both the victim's IP and the default gateway's IP with the attacker's MAC address.
- **Detect duplicate IP/MAC conflicts:**
  ```text
  arp.duplicate-address-detected
  ```
- **Inspect all ARP requests/replies:**
  ```text
  arp.opcode == 2                   # ARP replies only
  ```
- **Trace relayed victim traffic via attacker MAC/IP:**
  ```text
  eth.addr == <attacker_mac> && http
  ```

### 4.3 Identifying Hosts & Users (DHCP, NBNS, Kerberos)
Crucial for attributing an internal IP address to a specific hostname or Active Directory user account:

- **DHCP (Hostname & Requested/Assigned IP):**
  ```text
  dhcp
  dhcp.option.hostname contains "keyword"
  dhcp.option.dhcp == 3 && dhcp.option.requested_ip_address == <IP>
  ```
  *(Option `53`: `1`=Discover, `2`=Offer, `3`=Request, `5`=ACK)*
- **NetBIOS Name Service (NBNS — local Windows hostname resolution):**
  ```text
  nbns
  nbns.name contains "keyword" && nbns.flags.opcode == 5
  ```
- **Kerberos (AD username / service ticket correlation):**
  ```text
  kerberos.CNameString
  kerberos.CNameString contains "username"
  ```

### 4.4 Tunneling & Exfiltration (DNS, ICMP)
Attackers abuse allowed utility protocols to bypass firewalls for C2 communication or data exfiltration:

- **DNS Tunneling:**
  - Look for abnormally long or high-entropy subdomains (encoded data), repetitive queries to the same external TLD, or heavy use of `TXT` / `NULL` / `CNAME` records.
  - Filters:
    ```text
    dns
    dns.qry.name.len > 50
    dns.qry.type == 16
    ```
- **ICMP Tunneling:**
  - Standard ping payloads are small and predictable (e.g., 32 bytes on Windows, 56 bytes on Linux). Look for oversized ICMP Echo packets or readable ASCII/hex payloads hidden in the `data` field.
  - Filters:
    ```text
    icmp
    icmp.type == 8 && data.len > 64
    ```

### 4.5 Cleartext Protocol Analysis (FTP, HTTP)
- **FTP:** Transmits commands, credentials, and files unencrypted over TCP/21 (`ftp`) and TCP/20 / ephemeral ports (`ftp-data`).
  - Filter: `ftp || ftp-data`
  - Look for `USER`, `PASS`, `RETR` (download), `STOR` (upload), `230 Login successful`, `530 Login incorrect`, then use **Follow TCP Stream** or inspect `ftp-data` to recover transferred files.
- **HTTP:**
  - Inspect form submissions, stolen cookies, malicious downloads, and suspicious user-agents (`curl`, `python-requests`, `sqlmap`).
  - Filters: `http.request.method == "POST"`, `http.cookie`, `http.user_agent`.
  - Recover downloaded payloads via **`File → Export Objects → HTTP`**.

### 4.6 Encrypted Traffic Inspection (TLS / HTTPS)
- **Without decryption keys:** You can still inspect TLS metadata:
  - Server Name Indication (SNI) in `Client Hello`: `tls.handshake.type == 1`
  - Certificate details (`Server Hello` / `Certificate`): `tls.handshake.type == 11`
- **With session keys (`SSLKEYLOGFILE`):**
  1. Navigate to **`Edit → Preferences → Protocols → TLS`**.
  2. Set **`(Pre)-Master-Secret log filename`** to the key log file path.
  3. Wireshark decrypts the HTTPS session on the fly, exposing underlying `HTTP` / `HTTP2` streams and objects.

---

## 5. Built-in SOC Productivity Tools

- **Hunt Cleartext Credentials (`Tools → Credentials`):**
  - Automatically extracts plaintext usernames, passwords, and packet numbers across supported protocols (`HTTP Basic Auth`, `FTP`, `IMAP`, `POP`, `SMTP`).
- **Generate Firewall Countermeasures (`Tools → Firewall ACL Rules`):**
  - Converts a selected suspicious packet directly into ready-to-use deny/allow ACL rules for platforms such as **Netfilter (`iptables`)**, **IPFirewall (`ipfw`)**, **Cisco IOS**, and **PF** (filtering by source/destination IP, port, or MAC address).
