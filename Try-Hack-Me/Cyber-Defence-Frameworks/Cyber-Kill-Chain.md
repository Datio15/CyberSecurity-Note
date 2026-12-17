# Cyber Kill Chain — TryHackMe Write-up

> **Room:** [Cyber Kill Chain](https://tryhackme.com/room/cyberkillchainzmt) · **Module:** Cyber Defence Frameworks · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu **Cyber Kill Chain** của **Lockheed Martin (2011)**, framework mô tả 7 giai đoạn attacker phải trải qua để đạt mục tiêu. Defender dùng nó để **nhận diện và chặn** cuộc xâm nhập ở từng giai đoạn.

---

## Tổng quan 7 giai đoạn

```text
1. Reconnaissance ─► 2. Weaponization ─► 3. Delivery ─► 4. Exploitation
        ─► 5. Installation ─► 6. Command & Control ─► 7. Actions on Objectives
```

> Thuật ngữ "kill chain" có nguồn gốc **quân sự**: cấu trúc của một cuộc tấn công. **Phá vỡ bất kỳ mắt xích nào** là có thể dừng cả chuỗi.

---

## Task 2 — Reconnaissance

Thu thập thông tin về mục tiêu: hạ tầng, nhân viên, công nghệ.

- **Passive:** WHOIS, mạng xã hội, công cụ tìm kiếm, diễn đàn (OSINT).
- **Active:** social engineering, port scanning.
- **Email harvesting:** thu thập địa chỉ email để phục vụ phishing.

| Tool | Công dụng |
| :--- | :--- |
| **OSINT Framework** | Giao diện web tổng hợp các tool/tài nguyên OSINT |
| **theHarvester** | Thu thập email, tên, subdomain, IP từ nhiều nguồn |
| **Hunter.io** | Tìm thông tin liên hệ gắn với một domain |

**Q1: What is the name of the Intel Gathering Tool that is a web-based interface to the common tools and resources for open-source intelligence?**
> **Đáp án:** `OSINT Framework`

**Q2: What is the definition for the email gathering process during the stage of reconnaissance?**
> **Đáp án:** `email harvesting`

---

## Task 3 — Weaponization

Tạo hoặc mua "vũ khí" để đưa payload vào mục tiêu.

| Thuật ngữ | Ý nghĩa |
| :--- | :--- |
| **Malware** | Phần mềm độc hại |
| **Exploit** | Đoạn mã lợi dụng lỗ hổng của hệ thống |
| **Payload** | Mã độc chạy trên máy nạn nhân |

Ví dụ: **macro/VBA** độc hại trong file Office, USB nhiễm mã độc, công cụ C2, backdoor.

**Q: This term refers to a group of commands that perform a specific task. You can think of them as subroutines or functions that contain the code that most users use to automate routine tasks. But malicious actors tend to use them for malicious purposes and include them in Microsoft Office documents. Can you provide the term for it?**
> **Đáp án:** `Macro`

---

## Task 4 — Delivery

Cách đưa vũ khí tới nạn nhân:
- **Phishing email:** đính kèm file độc hoặc link độc.
- **USB nhiễm mã độc:** thả ở nơi công cộng, hoặc gửi qua bưu điện kèm logo công ty.
- **Watering hole attack:** chiếm một website mà **nhóm mục tiêu hay truy cập**, rồi chuyển hướng người dùng tới malware (drive-by download, pop-up giả, extension độc).

**Q: What do you call an attack targeting a specific group by infecting their frequently visited website?**
> **Đáp án:** `Watering hole attack`

---

## Task 5 — Exploitation

Mã của attacker **được thực thi** trên máy nạn nhân nhờ khai thác lỗ hổng:
- Macro độc hại (thường đi kèm phishing, có thể dẫn tới ransomware).
- **Zero-day:** lỗ hổng **nhà cung cấp chưa biết**, chưa có bản vá.
- **CVE đã biết** nhưng chưa được vá.

Sau khi vào được: **privilege escalation**, **lateral movement**. Dấu hiệu trong log: command line lạ, process bất thường, registry bị sửa, service mới.

**Q: What is the term for a cyber attack that exploits a software vulnerability that is unknown to software vendors?**
> **Đáp án:** `Zero-day`

---

## Task 6 — Installation

Cài **backdoor** để duy trì truy cập (**persistence**) kể cả khi mất kết nối, khi hệ thống được vá hoặc bị phát hiện:
- **Web shell** (ASP, PHP, JSP) trên web server — khó phát hiện.
- **Meterpreter** (Metasploit) — interactive shell.
- Tạo/sửa **Windows service** (`sc.exe`, `reg`).
- **Registry Run keys** / thư mục **Startup** → payload chạy mỗi khi đăng nhập.
- **Timestomping:** sửa timestamp của file để **qua mặt điều tra pháp chứng**.

**Q1: What technique is used to modify file time attributes to hide new or changes to existing files?**
> **Đáp án:** `Timestomping`

**Q2: What malicious script can be planted by an attacker on the web server to maintain access to the compromised system and enables the web server to be accessed remotely?**
> **Đáp án:** `Web Shell`

---

## Task 7 — Command & Control (C2)

Máy nạn nhân **beacon** (liên lạc định kỳ) về server C2 của attacker.

| Kênh C2 | Ghi chú |
| :--- | :--- |
| IRC | Kiểu cũ, dễ bị phát hiện nên ít dùng |
| **HTTP (80) / HTTPS (443)** | Hoà lẫn vào traffic web bình thường |
| **DNS** | Host gửi DNS request liên tục tới DNS server của attacker → **DNS Tunneling** |

**Q: What is the C2 communication where the victim makes regular DNS requests to a DNS server and domain which belong to an attacker?**
> **Đáp án:** `DNS Tunneling`

---

## Task 8 — Actions on Objectives (Exfiltration)

Attacker thực hiện mục tiêu cuối cùng:
- Thu thập credential, leo thang lên domain admin.
- Recon nội bộ, lateral movement.
- Thu thập và **exfiltrate** dữ liệu nhạy cảm.
- **Xoá backup và shadow copy** (thường thấy ở ransomware) để nạn nhân không khôi phục được.
- Ghi đè / phá huỷ dữ liệu.

**Q: What technology is included in Microsoft Windows that can create backup copies or snapshots of files or volumes on the computer, even when they are in use?**
> **Đáp án:** `Shadow Copy`

---

## Task 9 — Practice Analysis

Mở **static site**, gán mỗi kỹ thuật vào đúng giai đoạn:

| Kỹ thuật | Giai đoạn |
| :--- | :--- |
| Spearphishing Attachment | **Delivery** |
| Exploit Public-Facing Application | **Exploitation** |
| PowerShell | **Weaponization** |
| Dynamic Linker Hijacking | **Installation** |
| Fallback Channels | **Command & Control** |
| Data from Local System | **Actions on Objectives (Exfiltration)** |

**Q: What is the flag after you complete the static site?**
> **Đáp án:** `THM{7HR347_1N73L_12_4w35om3}`

---

## Task 10 — Conclusion: hạn chế của Cyber Kill Chain

- **Cũ** (2011), tập trung vào việc phòng thủ vành đai và malware.
- **Không bao quát insider threat** (mối đe doạ nội bộ).
- Không mô tả tốt các cuộc tấn công hiện đại không tuyến tính.

→ Nên dùng kết hợp với **MITRE ATT&CK** và **Unified Kill Chain**.

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Giao diện web tổng hợp tool OSINT | `OSINT Framework` |
| 2 | Thu thập email khi recon | `email harvesting` |
| 3 | Lệnh tự động hoá trong Office | `Macro` |
| 4 | Lây nhiễm website nhóm mục tiêu hay vào | `Watering hole attack` |
| 5 | Lỗ hổng nhà cung cấp chưa biết | `Zero-day` |
| 6 | Sửa thời gian của file | `Timestomping` |
| 6 | Script duy trì truy cập trên web server | `Web Shell` |
| 7 | C2 qua DNS | `DNS Tunneling` |
| 8 | Công nghệ snapshot của Windows | `Shadow Copy` |
| 9 | Flag | `THM{7HR347_1N73L_12_4w35om3}` |
