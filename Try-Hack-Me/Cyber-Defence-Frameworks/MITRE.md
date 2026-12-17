# MITRE — TryHackMe Write-up

> **Room:** [MITRE](https://tryhackme.com/room/mitre) · **Module:** Cyber Defence Frameworks · **Độ khó:** Medium
>
> **Mục tiêu:** Khám phá các tài nguyên MITRE cung cấp cho cộng đồng bảo mật: **ATT&CK**, **ATT&CK Navigator**, dùng ATT&CK cho **CTI**, **CAR**, **D3FEND**, **ATLAS**, **AADAPT**, Adversary Emulation Library và Caldera.
>
> Ghi chú tiếng Anh tổng quan về MITRE đã có ở [../MITRE.md](../MITRE.md). File này đi theo từng task kèm đáp án.

---

## Task 1 — Introduction

**MITRE** là tổ chức phi lợi nhuận của Mỹ, ngoài CVE còn phát triển nhiều dự án an ninh mạng mà Blue Team, Red Team và CTI dùng hằng ngày.

---

## Task 2 — ATT&CK Framework

**ATT&CK** (*Adversarial Tactics, Techniques, and Common Knowledge*) là kho kiến thức công khai về **TTP** của attacker, xây dựng từ các vụ tấn công thực tế. Ra đời năm **2013**, ban đầu chỉ cho Windows, sau mở rộng sang macOS, Linux, Cloud, Mobile, ICS.

| Thành phần | Trả lời câu hỏi | Ví dụ |
| :--- | :--- | :--- |
| **Tactic** | **Tại sao** — mục tiêu ở giai đoạn đó | Persistence, Defense Evasion |
| **Technique** | **Như thế nào** — cách đạt mục tiêu | `T1136` Create Account |
| **Sub-technique** | Biến thể cụ thể | `T1136.001` Local Account |
| **Procedure** | Cách **một nhóm cụ thể** thực hiện | APT33 dùng Ruler với tài khoản O365 bị chiếm |

- **Enterprise Matrix** có **14 tactic** theo vòng đời tấn công: Reconnaissance → Resource Development → Initial Access → Execution → Persistence → Privilege Escalation → Defense Evasion → Credential Access → Discovery → Lateral Movement → Collection → Command and Control → Exfiltration → Impact.
- Mỗi trang technique có: mô tả, procedure examples, **mitigations** (`Mxxxx`), **detection strategies** (`DETxxxx`).
- **Blue team** dùng để kiểm tra độ phủ detection; **Red team** dùng để lên kế hoạch mô phỏng tấn công.

**Q1: What Tactic does the Hide Artifacts technique belong to in the ATT&CK Matrix?**
> Mở [Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) → tìm *Hide Artifacts* (`T1564`).
>
> **Đáp án:** `Defense Evasion`

**Q2: Which ID is associated with the Create Account technique?**
> *Create Account* nằm trong cột Persistence → [attack.mitre.org/techniques/T1136](https://attack.mitre.org/techniques/T1136/).
>
> **Đáp án:** `T1136`

---

## Task 3 — ATT&CK in Operation

ATT&CK cung cấp **ngôn ngữ chung** và **ID duy nhất** cho hành vi attacker, tránh tình trạng mỗi vendor gọi một tên.

| Vai trò | Dùng ATT&CK để |
| :--- | :--- |
| CTI team | Dựng profile nhóm tấn công có thể hành động được |
| SOC analyst | Thêm ngữ cảnh và mức ưu tiên cho alert |
| Detection engineer | Map rule SIEM/EDR với technique, tìm lỗ hổng độ phủ |
| Incident responder | Map timeline sự cố theo tactic |
| Red / Purple team | Xây dựng kế hoạch mô phỏng tấn công |

**Ví dụ: Mustang Panda (`G0129`)**. Phishing để Initial Access, scheduled task để Persistence, obfuscate file, Ingress Tool Transfer cho C2.

**ATT&CK Navigator:** tải layer của nhóm (`G0129-enterprise-layer.json`) để thấy các technique được tô màu trên ma trận.

**Q1: In which country is Mustang Panda based?**
> **Đáp án:** `China`

**Q2: Which ATT&CK technique ID maps to Mustang Panda's Reconnaissance tactics?**
> Mở layer của G0129 trên Navigator → cột Reconnaissance chỉ có một technique được tô màu (Phishing for Information).
>
> **Đáp án:** `T1598`

**Q3: Which software is Mustang Panda known to use for Access Token Manipulation?**
> **Đáp án:** `Cobalt Strike`

---

## Task 4 — ATT&CK for Threat Intelligence

**Kịch bản:** Bạn là analyst của một công ty **hàng không** đang chuyển hạ tầng lên cloud. Cần tìm nhóm APT nhắm vào ngành hàng không, các TTP của nhóm đó và lỗ hổng trong phòng thủ.

**Quy trình:** trang Groups → trang của nhóm + Navigator layer → trang technique (procedure, mitigation, detection).

**Q1: Which APT group has targeted the aviation sector and has been active since at least 2013?**
> Vào [attack.mitre.org/groups](https://attack.mitre.org/groups/) → `Ctrl+F` "aviation".
>
> **Đáp án:** `APT33` *(nhóm bị nghi là của Iran, `G0064`)*

**Q2: Which ATT&CK sub-technique used by this group is a key area of concern for companies using Office 365?**
> Trên trang G0064 → tìm "Office 365" → **Valid Accounts: Cloud Accounts** (`T1078.004`).
>
> **Đáp án:** `Cloud Accounts`

**Q3: According to ATT&CK, what tool is linked to the APT group and the sub-technique you identified?**
> Trang `T1078.004` → Procedure Examples.
>
> **Đáp án:** `Ruler` *(`S0358`)*

**Q4: Which mitigation strategy advises removing inactive or unused accounts to reduce exposure to this sub-technique?**
> **Đáp án:** `User Account Management` *(`M1018`)*

**Q5: What Detection Strategy ID would you implement to detect abused or compromised cloud accounts?**
> Bảng Detection Strategy ngay dưới Mitigations trên trang `T1078.004`.
>
> **Đáp án:** `DET0546`

---

## Task 5 — Cyber Analytics Repository (CAR)

**CAR** là kho **analytic đã được kiểm chứng**, xây dựng trên ATT&CK. Mỗi analytic có pseudocode, câu truy vấn mẫu (Splunk, LogPoint...), đôi khi có cả unit test, và các metadata như information domain, data subtype, **analytic type**, platform. CAR cũng có Navigator layer riêng.

**Q1: Which ATT&CK Tactic is associated with CAR-2019-07-001?**
> [car.mitre.org/analytics/CAR-2019-07-001](https://car.mitre.org/analytics/CAR-2019-07-001/) → map với `T1222` File and Directory Permissions Modification.
>
> **Đáp án:** `Defense Evasion`

**Q2: What is the Analytic Type for Access Permission Modification?**
> **Đáp án:** `Situational Awareness`

---

## Task 6 — MITRE D3FEND Framework

**D3FEND** là ma trận các **kỹ thuật phòng thủ** với từ vựng chung cho các biện pháp kiểm soát (7 tactic phòng thủ). Mỗi kỹ thuật phòng thủ được liên kết với các technique ATT&CK và với **digital artifact** mà nó dựa vào. Ví dụ: **Credential Rotation** (`D3-CRO`) hạn chế việc dùng lại credential bị đánh cắp.

**Q1: Which sub-technique of User Behavior Analysis would you use to analyze the geolocation data of user logon attempts?**
> **Đáp án:** `User Geolocation Logon Pattern Analysis` *(`D3-UGLPA`)*

**Q2: Which digital artifact does this sub-technique rely on analyzing?**
> **Đáp án:** `Network Traffic`

---

## Task 7 — Other MITRE Projects

| Dự án | Mô tả |
| :--- | :--- |
| **Adversary Emulation Library** | Kế hoạch mô phỏng từng bước cho các nhóm tấn công thực tế, duy trì bởi **CTID** (Center for Threat-Informed Defense) |
| **Caldera** | Công cụ **tự động mô phỏng adversary** dựa trên ATT&CK, dùng cho red/blue team exercise và test detection |
| **AADAPT** | Ma trận tactic/technique tấn công vào **công nghệ thanh toán tài sản số** (blockchain, smart contract, ví) |
| **ATLAS** | Ma trận các mối đe doạ nhắm vào **hệ thống AI/ML** |

**Q1: What technique ID is associated with Scrape Blockchain Data in the AADAPT framework?**
> **Đáp án:** `ADT3025`

**Q2: Which tactic does LLM Prompt Obfuscation belong to in the ATLAS framework?**
> [atlas.mitre.org/techniques/AML.T0068](https://atlas.mitre.org/techniques/AML.T0068).
>
> **Đáp án:** `Defense Evasion`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Tactic của Hide Artifacts | `Defense Evasion` |
| 2 | ID của Create Account | `T1136` |
| 3 | Quốc gia của Mustang Panda | `China` |
| 3 | Technique Recon của Mustang Panda | `T1598` |
| 3 | Software cho Access Token Manipulation | `Cobalt Strike` |
| 4 | APT nhắm ngành hàng không từ 2013 | `APT33` |
| 4 | Sub-technique liên quan Office 365 | `Cloud Accounts` |
| 4 | Tool liên kết | `Ruler` |
| 4 | Mitigation xoá tài khoản không dùng | `User Account Management` |
| 4 | Detection Strategy ID | `DET0546` |
| 5 | Tactic của CAR-2019-07-001 | `Defense Evasion` |
| 5 | Analytic Type | `Situational Awareness` |
| 6 | Sub-technique phân tích geolocation | `User Geolocation Logon Pattern Analysis` |
| 6 | Digital artifact | `Network Traffic` |
| 7 | ID của Scrape Blockchain Data | `ADT3025` |
| 7 | Tactic của LLM Prompt Obfuscation | `Defense Evasion` |
