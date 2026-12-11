# MITRE Frameworks — SOC Study Notes

Structured notes from TryHackMe's **MITRE** room (*SOC Level 1 — Cyber Defence Frameworks*), summarizing core MITRE resources used by Blue Teams, Threat Intelligence analysts, and Detection Engineers.

---

## Table of Contents

- [1. Core Terminology](#1-core-terminology)
- [2. MITRE ATT&CK® Framework & Matrix](#2-mitre-attck-framework--matrix)
- [3. ATT&CK Navigator](#3-attck-navigator)
- [4. ATT&CK for Cyber Threat Intelligence (CTI)](#4-attck-for-cyber-threat-intelligence-cti)
- [5. MITRE CAR (Cyber Analytics Repository)](#5-mitre-car-cyber-analytics-repository)
- [6. MITRE ENGAGE](#6-mitre-engage)
- [7. MITRE D3FEND](#7-mitre-d3fend)
- [8. Other Complementary MITRE Resources](#8-other-complementary-mitre-resources)
- [9. How a SOC Analyst Uses These Together](#9-how-a-soc-analyst-uses-these-together)

---

## 1. Core Terminology

- **MITRE:** A not-for-profit organization maintaining widely adopted cybersecurity knowledge bases and open standards (such as CVE, CWE, and ATT&CK).
- **APT (Advanced Persistent Threat):** Well-resourced, stealthy, long-term threat actors (often nation-state or state-sponsored groups) conducting sustained campaigns against specific targets.
- **TTPs (Tactics, Techniques, and Procedures):**
  - **Tactics (*Why*):** The adversary's tactical goal or objective at a given stage (e.g., *Initial Access*, *Persistence*, *Privilege Escalation*).
  - **Techniques (*How*):** Specific methods used to achieve a tactic (e.g., *Phishing* `T1566`, *Valid Accounts* `T1078`), further broken down into **Sub-techniques** (e.g., `T1566.001` Spearphishing Attachment).
  - **Procedures (*Exact Implementation*):** Concrete commands, tools, or step-by-step behaviors observed in real-world intrusions by specific threat groups.

---

## 2. MITRE ATT&CK® Framework & Matrix

**ATT&CK** (*Adversarial Tactics, Techniques, and Common Knowledge*) is a globally accessible knowledge base of adversary behavior built from real-world incident observations.

- **Matrices:** Organized primarily into **Enterprise** (Windows, macOS, Linux, Cloud, Containers, Network), **Mobile**, and **ICS**.
- **Key Entities Linked on Each Technique Page:**
  - **ID & Sub-techniques:** e.g., `T1059` (Command and Scripting Interpreter) → `T1059.001` (PowerShell).
  - **Procedure Examples:** Real-world usage by **Groups** (`Gxxxx`) and **Software** (`Sxxxx`).
  - **Mitigations (`Mxxxx`):** Preventive controls (e.g., `M1017` User Training, `M1026` Privileged Account Management).
  - **Detection & Data Sources:** Telemetry required to spot the technique (e.g., *Process Creation*, *Command Execution*, *Network Traffic*, *Windows Registry*).

---

## 3. ATT&CK Navigator

**ATT&CK Navigator** is an interactive web application for visualizing, annotating, and layering ATT&CK matrices.

- **Common SOC & Detection Engineering Uses:**
  - **Threat Group Profiling:** Load and overlay techniques used by specific APT groups targeting your industry.
  - **Detection Coverage Mapping:** Color-code techniques based on SIEM/EDR rule maturity (e.g., *Green = Covered*, *Yellow = Partial*, *Red = Blind Spot*).
  - **Layer Comparison:** Compare multiple threat groups or gap-assess current defensive telemetry against high-priority TTPs.

---

## 4. ATT&CK for Cyber Threat Intelligence (CTI)

Instead of relying solely on volatile atomic indicators (IP addresses, file hashes) that attackers change easily, CTI teams map threat reports to **ATT&CK TTPs**:

- **Adversary Profiling:** Track which **Groups** (`Gxxxx`), **Campaigns** (`Cxxxx`), and **Software/Tools** (`Sxxxx`) target a sector, and identify shared behavioral patterns.
- **Prioritizing Defenses:** Focus SIEM alerts and hardening on recurring techniques used across relevant threat actors rather than chasing one-off IOCs.

---

## 5. MITRE CAR (Cyber Analytics Repository)

**CAR** is a knowledge base of **detection analytics** developed by MITRE and mapped directly to the ATT&CK model.

- **What each CAR analytic provides:**
  - Linked ATT&CK Tactics/Techniques and required data model fields (e.g., `Process`, `File`, `Network`).
  - **Pseudocode logic** describing the detection behavior independently of vendor lock-in.
  - **Tool implementations** (such as Splunk SPL, EQL, or Sigma-like detection logic) that analysts can adapt to their SIEM/EDR for threat hunting and alert creation.

---

## 6. MITRE ENGAGE

**MITRE ENGAGE** (formerly known as *MITRE Shield*) focuses on **adversary engagement** — actively interacting with attackers rather than relying purely on passive defense.

- **Core Concepts:**
  - **Denial & Deception:** Using decoys, honeypots, honey-tokens, and misleading artifacts to slow attackers down, force mistakes, and divert them away from real assets.
  - **Strategic Engagement Goals:** Expose adversary tools/TTPs, increase operational cost for the attacker, and gather higher-fidelity threat intelligence safely.

---

## 7. MITRE D3FEND

**D3FEND** (*Detection, Denial, and Disruption Framework Empowering Network Defense*) is the **defensive counterpart** to ATT&CK.

- While ATT&CK catalogues *how attackers operate*, **D3FEND** structures *how defenders counter them* across defensive tactics:
  - **Model, Harden, Detect, Isolate, Deceive, Evict** (and Restore).
- **Digital Artifact Graph:** Maps relationships between defensive countermeasures, system artifacts (e.g., *Process*, *Network Traffic*, *Authentication Event*), and the specific ATT&CK offensive techniques they mitigate or detect.

---

## 8. Other Complementary MITRE Resources

| Resource | Purpose |
| :--- | :--- |
| **Adversary Emulation Plans** | Detailed playbooks simulating real APT groups (e.g., APT29, FIN6) so defenders can test detections end-to-end. |
| **CALDERA** | Automated adversary emulation platform built on ATT&CK to run repeatable red/purple-team exercises. |
| **MITRE ATLAS** | *Adversarial Threat Landscape for Artificial-Intelligence Systems* — ATT&CK-style matrix targeting AI/ML systems. |

---

## 9. How a SOC Analyst Uses These Together

1. **Triage & Map (`ATT&CK`):** An alert fires (e.g., suspicious encoded PowerShell) → map behavior to `T1059.001` and check related attacker follow-on steps (credential access, lateral movement).
2. **Build/Tune Detections (`CAR`):** Translate CAR analytics and required data sources (e.g., Sysmon Event ID 1 / Process Creation) into SIEM queries.
3. **Select Countermeasures (`D3FEND`):** Identify defensive hardening and isolation actions that break the mapped attack technique.
4. **Track Coverage (`Navigator`):** Visualize detection gaps across the matrix and prioritize new SIEM rules or deception decoys (**ENGAGE**).
