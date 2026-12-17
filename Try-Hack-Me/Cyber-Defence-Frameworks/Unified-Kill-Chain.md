# Unified Kill Chain — TryHackMe Write-up

> **Room:** [Unified Kill Chain](https://tryhackme.com/room/unifiedkillchain) · **Module:** Cyber Defence Frameworks · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu **Unified Kill Chain (UKC)**. Đây là framework 18 giai đoạn, ra đời năm 2017 (Paul Pols), kết hợp và bổ sung cho **Cyber Kill Chain** của Lockheed Martin và **MITRE ATT&CK**.

---

## Task 2 — What is a "Kill Chain"

**Kill chain** = chuỗi các bước attacker (hacker, APT) dùng để đạt mục tiêu. Ví dụ: scan lỗ hổng → khai thác lỗ hổng web → leo thang đặc quyền.

Defender dùng kill chain để: hiểu cuộc tấn công, **đặt biện pháp phòng ngừa trước** và **cắt đứt** cuộc tấn công đang diễn ra.

**Q: Where does the term "Kill Chain" originate from?**
> **Đáp án:** `military`

---

## Task 3 — What is "Threat Modelling"

**Threat modelling** = chuỗi bước cải thiện bảo mật bằng cách nhận diện rủi ro:
1. Xác định **hệ thống/ứng dụng cần bảo vệ** và chức năng của chúng.
2. Đánh giá **lỗ hổng** và cách chúng có thể bị khai thác.
3. Lập **kế hoạch hành động**.
4. Ban hành **chính sách** để không tái diễn (SDLC, đào tạo chống phishing...).

Các framework threat modelling: **STRIDE, DREAD, CVSS**. UKC giúp map **bề mặt tấn công** và cách hệ thống có thể bị khai thác.

**Q: What is the technical term for a piece of software or hardware in IT (Information Technology?)**
> **Đáp án:** `asset`

---

## Task 4 — Introducing the Unified Kill Chain

| # | Giai đoạn | Mô tả |
| :-: | :--- | :--- |
| 1 | Reconnaissance | Nghiên cứu, chọn mục tiêu (active/passive) |
| 2 | Weaponization | Chuẩn bị hạ tầng, tool, exploit, malware |
| 3 | Delivery | Đưa vũ khí tới mục tiêu (phishing, USB, link độc) |
| 4 | Social Engineering | Thao túng con người làm điều không an toàn |
| 5 | Exploitation | Khai thác lỗ hổng để có chỗ đứng ban đầu |
| 6 | Persistence | Duy trì sự hiện diện lâu dài |
| 7 | **Defense Evasion** | Né tránh phát hiện và các biện pháp phòng thủ |
| 8 | Command & Control | Liên lạc với hệ thống đã kiểm soát |
| 9 | Pivoting | Đi vòng qua máy đã chiếm để tới host không truy cập trực tiếp được |
| 10 | Discovery | Khám phá môi trường |
| 11 | Privilege Escalation | Nâng quyền |
| 12 | Execution | Chạy mã của attacker |
| 13 | Credential Access | Lấy credential |
| 14 | Lateral Movement | Di chuyển ngang sang hệ thống khác |
| 15 | Collection | Thu thập dữ liệu mục tiêu |
| 16 | **Exfiltration** | Đưa dữ liệu ra khỏi mạng |
| 17 | Impact | Thao túng, gián đoạn, phá huỷ hệ thống/dữ liệu |
| 18 | **Objectives** | Mục tiêu chiến lược cuối cùng |

### UKC vs Cyber Kill Chain

| | Cyber Kill Chain | Unified Kill Chain |
| :--- | :--- | :--- |
| Năm | 2011 | 2017 |
| Số giai đoạn | 7 | 18 |
| Phù hợp | Tổ chức mới bắt đầu, cần cái nhìn tổng quát | Tổ chức trưởng thành, cần phân tích chi tiết tấn công hiện đại |
| Đặc điểm | Tuyến tính, tập trung malware / vành đai | Chi tiết, bao quát cả hoạt động **bên trong mạng** sau khi xâm nhập |

**Q1: In what year was the Unified Kill Chain framework released?**
> **Đáp án:** `2017`

**Q2: According to the Unified Kill Chain, how many phases are there to an attack?**
> **Đáp án:** `18`

**Q3: What is the name of the attack phase where an attacker employs techniques to evade detection?**
> **Đáp án:** `Defense Evasion`

**Q4: What is the name of the attack phase where an attacker employs techniques to remove data from a network?**
> **Đáp án:** `Exfiltration`

**Q5: What is the name of the attack phase where an attacker achieves their objectives?**
> **Đáp án:** `Objectives`

---

## Task 5 — Phase: In (Initial Foothold)

Mục tiêu: **xâm nhập được vào hệ thống**.

| Giai đoạn | MITRE Tactic | Ý nghĩa |
| :--- | :--- | :--- |
| Reconnaissance | TA0043 | Thu thập thông tin mục tiêu |
| Weaponization | TA0001 | Chuẩn bị hạ tầng & công cụ (kể cả **dựng server C2**) |
| Social Engineering | TA0001 | Lừa người dùng hỗ trợ (vô tình hoặc cố ý) |
| Exploitation | TA0002 | Khai thác lỗ hổng để chạy mã |
| Persistence | TA0003 | Duy trì truy cập |
| Defense Evasion | TA0005 | Tránh bị phát hiện |
| Command & Control | TA0011 | Thiết lập kênh liên lạc |
| Pivoting | TA0008 | Dùng máy đã chiếm làm bàn đạp |

**Q1: What is an example of a tactic to gain a foothold using emails?**
> **Đáp án:** `Phishing`

**Q2: Impersonating an employee to request a password reset is a form of what?**
> **Đáp án:** `Social Engineering`

**Q3: An adversary setting up the Command & Control server infrastructure is what phase of the Unified Kill Chain?**
> **Đáp án:** `Weaponization` — việc **dựng hạ tầng** C2 thuộc Weaponization, không phải giai đoạn C&C.

**Q4: Exploiting a vulnerability present on a system is what phase of the Unified Kill Chain?**
> **Đáp án:** `Exploitation`

**Q5: Moving from one system to another is an example of?**
> **Đáp án:** `Pivoting`

**Q6: Leaving behind a malicious service that allows the adversary to log back into the target is what?**
> **Đáp án:** `Persistence`

---

## Task 6 — Phase: Through (Network Propagation)

Đã vào được mạng, attacker **mở rộng quyền truy cập và đặc quyền**.

| Giai đoạn | MITRE Tactic | Ý nghĩa |
| :--- | :--- | :--- |
| Pivoting | TA0008 | Bàn đạp sang mạng khác |
| Discovery | TA0007 | Thu thập thông tin hệ thống, user, mạng |
| Privilege Escalation | TA0004 | Nâng quyền (admin, SYSTEM, root) |
| Execution | TA0002 | Triển khai và chạy payload |
| Credential Access | TA0006 | Lấy credential hợp lệ để trà trộn |
| Lateral Movement | TA0008 | Di chuyển ngang tới hệ thống khác |

**Q1: As a SOC analyst, you pick up numerous alerts pointing to failed login attempts from an administrator account. What stage of the kill chain would an attacker be seeking to achieve?**
> **Đáp án:** `Privilege Escalation`

**Q2: Mimikatz, a known post-exploitation tool, was recently detected running on the IT Manager's computer. Upon further investigation, you discover that Mimikatz accessed the computer's memory where authentication secrets are stored. What is the primary objective of this tool?**
> **Đáp án:** `Credential Dumping` — Mimikatz trích xuất mật khẩu, hash, PIN, Kerberos ticket từ bộ nhớ LSASS.

---

## Task 7 — Phase: Out (Action on Objectives)

Attacker thực hiện mục tiêu, ảnh hưởng tới **CIA triad** (Confidentiality, Integrity, Availability).

| Giai đoạn | MITRE Tactic | Ý nghĩa |
| :--- | :--- | :--- |
| Collection | TA0009 | Thu thập dữ liệu giá trị |
| Exfiltration | TA0010 | Đánh cắp dữ liệu, né phát hiện |
| Impact | TA0040 | Phá hoại tính toàn vẹn & sẵn sàng (ransomware, xoá dữ liệu) |
| Objectives | — | Mục tiêu chiến lược (tài chính, chính trị, uy tín...) |

**Q1: While monitoring the network as a SOC analyst, you realise that there is a spike in the network activity, and all the traffic is outbound to an unknown IP address. What stage could describe this activity?**
> **Đáp án:** `Exfiltration`

**Q2: Personally identifiable information (PII) has been released to the public by an adversary, and your organisation is facing scrutiny for the breach. What part of the CIA triad would be affected by this action?**
> **Đáp án:** `Confidentiality`

---

## Task 8 — Practical

Mở **static site**, gán mỗi kịch bản vào đúng giai đoạn UKC:

| Kịch bản | Giai đoạn |
| :--- | :--- |
| Attacker dùng tool thu thập thông tin hệ thống | **Reconnaissance** |
| Cài script độc hại để truy cập lại sau này | **Persistence** |
| Máy bị chiếm được điều khiển từ server của attacker | **Command and Control** |
| Dùng máy bị chiếm để truy cập server khác cùng mạng | **Pivoting** |
| Đánh cắp database và bán cho bên thứ ba | **Action on Objectives** |

**Q: Match the scenario prompt to the correct phase of the Unified Kill Chain to reveal the flag at the end. What is the flag?**
> **Đáp án:** `THM{UKC_SCENARIO}`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Nguồn gốc thuật ngữ Kill Chain | `military` |
| 3 | Thuật ngữ cho phần mềm/phần cứng IT | `asset` |
| 4 | Năm ra đời UKC | `2017` |
| 4 | Số giai đoạn | `18` |
| 4 | Giai đoạn né phát hiện | `Defense Evasion` |
| 4 | Giai đoạn đưa dữ liệu ra ngoài | `Exfiltration` |
| 4 | Giai đoạn đạt mục tiêu | `Objectives` |
| 5 | Chiến thuật dùng email | `Phishing` |
| 5 | Giả danh nhân viên xin reset mật khẩu | `Social Engineering` |
| 5 | Dựng hạ tầng C2 | `Weaponization` |
| 5 | Khai thác lỗ hổng | `Exploitation` |
| 5 | Di chuyển giữa các hệ thống | `Pivoting` |
| 5 | Để lại service độc để quay lại | `Persistence` |
| 6 | Nhiều login thất bại tài khoản admin | `Privilege Escalation` |
| 6 | Mục đích của Mimikatz | `Credential Dumping` |
| 7 | Traffic outbound tăng vọt | `Exfiltration` |
| 7 | PII bị công khai | `Confidentiality` |
| 8 | Flag | `THM{UKC_SCENARIO}` |
