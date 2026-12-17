# Summit — TryHackMe Write-up

> **Room:** [Summit](https://tryhackme.com/room/summit) · **Module:** Cyber Defence Frameworks · **Loại:** Challenge · **Độ khó:** Easy
>
> **Mục tiêu:** Một pentester (Sphinx) giả làm attacker, liên tục gửi malware mới. Bạn dùng console **PicoSecure** để phát hiện và chặn từng mẫu, **leo dần lên đỉnh Pyramid of Pain** cho tới khi attacker bỏ cuộc.

---

## Công cụ trong PicoSecure

| Công cụ | Dùng cho tầng |
| :--- | :--- |
| **Malware Sandbox** | Phân tích mẫu, lấy hash, network/registry/file activity |
| **Manage Hashes** (hash blocklist) | Hash Values |
| **Firewall Rule Manager** | IP Addresses |
| **DNS Rule Manager** | Domain Names |
| **Sigma Rule Builder** | Host Artifacts, Network Artifacts, Tools, TTPs |

Mỗi khi chặn thành công, Sphinx gửi email kèm **flag** và **mẫu tiếp theo** vào Mailbox.

---

## sample1.exe — Hash Values 🟢

1. Mailbox → mẫu `sample1.exe` → **Scan with Malware Sandbox**.
2. Lấy hash từ kết quả phân tích:
   - MD5: `cbda8ae000aa9cbe7c8b982bae006c2a`
3. **Manage Hashes** → thêm hash vào blocklist.

**Q1: What is the first flag you receive after successfully detecting sample1.exe?**
> **Đáp án:** `THM{f3cbf08151a11a6a331db9c6cf5f4fe4}`

> Attacker chỉ cần sửa một byte để có hash mới → lên tầng tiếp theo.

---

## sample2.exe — IP Addresses 🟢

Sandbox cho thấy kết nối ra ngoài tới **`154.35.10.113:4444`**.

**Firewall Rule Manager → Create Firewall Rule:**

| Trường | Giá trị |
| :--- | :--- |
| Type | **Egress** |
| Source IP | Any |
| Destination IP | `154.35.10.113` |
| Action | **Deny** |

**Q2: What is the second flag you receive after successfully detecting sample2.exe?**
> **Đáp án:** `THM{2ff48a3421a938b388418be273f4806d}`

---

## sample3.exe — Domain Names 🟡

Attacker đổi IP nhưng vẫn dùng domain **`emudyn.bresonicz.info`**.

**DNS Rule Manager → Create DNS Rule:**

| Trường | Giá trị |
| :--- | :--- |
| Rule Name | tuỳ chọn |
| Category | Malware |
| Domain Name | `emudyn.bresonicz.info` |
| Action | **Deny** |

**Q3: What is the third flag you receive after successfully detecting sample3.exe?**
> **Đáp án:** `THM{4eca9e2f61a19ecd5df34c788e7dce16}`

---

## sample4.exe — Host Artifacts 🟠

Sandbox ghi nhận sample **ghi vào registry** để **tắt Windows Defender realtime protection**:

```text
Key:   HKLM\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection
Name:  DisableRealtimeMonitoring
Value: 1
```

**Sigma Rule Builder → Sysmon Event Logs → Registry Modifications:**

| Trường | Giá trị |
| :--- | :--- |
| Registry Key | `HKLM\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection` |
| Registry Name | `DisableRealtimeMonitoring` |
| Value | `1` |
| ATT&CK ID | **Defense Evasion** (TA0005) |

**Q4: What is the fourth flag you receive after successfully detecting sample4.exe?**
> **Đáp án:** `THM{c956f455fc076aea829799c0876ee399}`

---

## sample5.exe — Network Artifacts 🟠

Sphinx gửi kèm file log kết nối. Thấy một mẫu **beacon** đều đặn: kết nối ra ngoài tới `51.102.10.19` với gói tin **97 byte**, **mỗi 30 phút**. Attacker có thể đổi IP/port, nhưng **kích thước và chu kỳ beacon** là đặc trưng của công cụ C2.

**Sigma Rule Builder → Sysmon Event Logs → Network Connections:**

| Trường | Giá trị |
| :--- | :--- |
| Remote IP | Any |
| Remote Port | Any |
| Size (bytes) | `97` |
| Frequency (seconds) | `1800` |
| ATT&CK ID | **Command and Control** (TA0011) |

**Q5: What is the fifth flag you receive after successfully detecting sample5.exe?**
> **Đáp án:** `THM{46b21c4410e47dc5729ceadef0fc722e}`

---

## sample6.exe — TTPs 🔴

File `commands.log` cho thấy attacker chạy hàng loạt lệnh recon và **ghi kết quả vào `%temp%\exfiltr8.log`** trước khi exfiltrate. Đây là **hành vi (TTP)**: dù đổi tool, IP hay domain, attacker vẫn làm theo cách này (*Automated Exfiltration* `T1020`).

**Sigma Rule Builder → Sysmon Event Logs → File Creation and Modification:**

| Trường | Giá trị |
| :--- | :--- |
| File Path | `%temp%` |
| File Name | `exfiltr8.log` |
| ATT&CK ID | **Exfiltration** (TA0010) |

**Q6: What is the final flag you receive from Sphinx?**
> **Đáp án:** `THM{c8951b2ad24bbcbac60c16cf2c83d92c}`

---

## Bài học

```text
Hash  →  IP  →  Domain  →  Host Artifact  →  Network Artifact  →  TTP
dễ vượt qua ───────────────────────────────────────────────►  attacker phải bỏ cuộc
```

Detection dựa trên **hành vi** (registry tắt Defender, beacon có kích thước/chu kỳ cố định, cách staging dữ liệu) khó bị né hơn nhiều so với chặn hash hay IP.

## Tổng hợp đáp án

| # | Mẫu | Tầng | Flag |
| :-: | :--- | :--- | :--- |
| 1 | sample1.exe | Hash | `THM{f3cbf08151a11a6a331db9c6cf5f4fe4}` |
| 2 | sample2.exe | IP | `THM{2ff48a3421a938b388418be273f4806d}` |
| 3 | sample3.exe | Domain | `THM{4eca9e2f61a19ecd5df34c788e7dce16}` |
| 4 | sample4.exe | Host Artifact | `THM{c956f455fc076aea829799c0876ee399}` |
| 5 | sample5.exe | Network Artifact | `THM{46b21c4410e47dc5729ceadef0fc722e}` |
| 6 | sample6.exe | TTP | `THM{c8951b2ad24bbcbac60c16cf2c83d92c}` |
