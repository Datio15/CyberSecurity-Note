# Alert Triage With Splunk — TryHackMe Write-up

> **Room:** [Alert Triage With Splunk](https://tryhackme.com/room/alerttriagewithsplunk) · **Module:** SIEM Triage for SOC · **Độ khó:** Medium
>
> **Mục tiêu:** Dùng Splunk để triage 3 alert thực tế: **brute force SSH trên Linux**, **persistence qua scheduled task trên Windows** và **web shell trên web server**. Quyết định True/False Positive và escalate đúng cách.

> 💡 Dùng time range **All Time** khi tìm kiếm trong lab.

---

## Mục lục

- [Task 2 — Initial Access Alert (Linux)](#task-2--initial-access-alert-linux)
- [Task 3 — Persistence Alert (Windows)](#task-3--persistence-alert-windows)
- [Task 4 — Possible Web Shell Alert](#task-4--possible-web-shell-alert)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 2 — Initial Access Alert (Linux)

### Alert

| Trường | Giá trị |
| :--- | :--- |
| Alert Name | Brute Force Activity Detection |
| Time | 17/09/2025 9:00:21 AM |
| Target Host | `tryhackme-2404` |
| Source IP | `10.10.242.248` |
| Index | `linux-alert` |

### Phân tích ngữ cảnh trước khi vào SIEM

- **IP nguồn là IP nội bộ** → nếu là attacker thì họ **đã ở trong mạng** (có thể qua VPN bị chiếm hoặc máy bị xâm nhập).
- Hostname không cho biết nhiều, có thể là server; thời gian 9 AM nằm trong giờ làm việc.

### Điều tra

**Bước 1 — Xem toàn bộ login thành công / thất bại / user không tồn tại:**

```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| search "Accepted password for" OR "Failed password for" OR "Invalid user"
| sort + _time
```

→ Rất nhiều event, có cả các lần thử với **user không tồn tại** (attacker đang dò username).

**Bước 2 — Đếm số lần thử theo từng user:**

```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| rex field=_raw "^\d{4}-\d{2}-\d{2}T[^\s]+\s+(?<log_hostname>\S+)"
| rex field=_raw "sshd\[\d+\]:\s*(?<action>Failed|Accepted)\s+\S+\s+for(?: invalid user)? (?<username>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count values(action) values(src_ip) as src_ip values(log_hostname) as hostname by username
```

→ 4 user bị nhắm tới, nhưng **`john.smith` có tới 503 lần thử** và là user duy nhất có `Accepted` → **brute force thành công**.

**Kết luận:** ✅ **True Positive** → escalate ngay lên L2.

**Câu hỏi còn mở cho L2/IR:** Vì sao attacker có IP nội bộ, đã ở trong mạng bao lâu? Làm sao họ biết username? Họ đã làm gì sau khi vào được `tryhackme-2404`?

### Câu hỏi

**Q1: How many failed login attempts were made on the user john.smith?**
> **Đáp án:** `500`

**Q2: What was the duration of the brute force attack in minutes?** *(lấy thời điểm event đầu và cuối của chuỗi Failed password)*
> **Đáp án:** `9`

**Q3: What username was the attacker able to privilege escalate to?** *(tìm `sudo` / `su` sau khi john.smith đăng nhập)*
> **Đáp án:** `root`

**Q4: What is the name of the user account created by the attacker for persistence?** *(tìm `useradd`)*
> **Đáp án:** `system-utm`

---

## Task 3 — Persistence Alert (Windows)

### Alert

| Trường | Giá trị |
| :--- | :--- |
| Alert Name | Potential Task Scheduler Persistence Identified |
| Time | 30/08/2025 10:06:07 AM |
| Target Host | `WIN-H015` |
| User | `oliver.thompson` |
| Task Name | `AssessmentTaskOne` |
| Index | `win-alert` |

### Phân tích ngữ cảnh

- **Đừng nhảy ngay vào SIEM.** Xác định host là **server hay workstation**: server thường có tiền tố `SRV`, `WEB`, `MYSQL`; workstation thường là `WIN`, `HOST` → `WIN-H015` là **workstation**.
- Tra **identity table** để biết vai trò của user: `Oliver Thompson` là **System Engineer**. Nhân viên HR tạo scheduled task thì rất lạ, còn IT thì có thể bình thường → cần xem task làm gì.

### Điều tra

**Event ID 4698 = scheduled task được tạo:**

```spl
index="win-alert" EventCode=4698 AssessmentTaskOne
| table _time EventCode user_name host Task_Name Message
```

Đọc trường `Message` (XML của task):
- **Triggers:** chạy **hằng ngày** vào cùng một giờ trên workstation → bất thường.
- **Exec:** dùng `certutil` tải `rv.exe` từ domain `tryhotme` về thư mục Temp, đổi tên thành `DataCollector.exe`, rồi chạy bằng `Start-Process` (PowerShell).
- **Principals:** chạy dưới quyền `oliver.thompson`.

**Kết luận:** ✅ **True Positive** (LOLBin `certutil` tải payload + persistence) → escalate L2; tra domain trên các nền tảng Threat Intel.

### Câu hỏi

**Q1: What is the ProcessId of the process that created this malicious task?**
> **Đáp án:** `5816`

**Q2: What is the name of the parent process for the process that created this malicious task?**
> **Đáp án:** `cmd.exe`

**Q3: Which local group did the attacker enumerate during discovery?** *(tìm `net localgroup`)*
> **Đáp án:** `Administrators`

**Q4: What is the name of the workstation from which the Threat Actor logged into this host?** *(Event 4624 — trường `Workstation_Name`)*
> **Đáp án:** `Dev-QA-Server`

---

## Task 4 — Possible Web Shell Alert

### Alert

| Trường | Giá trị |
| :--- | :--- |
| Alert Name | Potential Web Shell Upload Detected |
| Time | 14/09/2025 09:31:51 AM |
| Resource | `http://web.trywinme.thm` |
| Suspicious IP | `171.251.232.40` |
| Index | `web-alert` |

### Điều tra

**Bước 1 — Toàn bộ hoạt động của IP nghi ngờ theo thời gian:**

```spl
index=web-alert 171.251.232.40
| table _time clientip useragent uri_path method status
| sort + _time
```

→ Ban đầu là User-Agent **`Mozilla/5.0 (Hydra)`** → **brute force** trang đăng nhập bằng Hydra.

**Bước 2 — Loại traffic Hydra, xem các POST còn lại:**

```spl
index=web-alert 171.251.232.40 useragent!="Mozilla/5.0 (Hydra)" method="POST"
| table _time method status clientip useragent uri_path referer referer_domain
| sort + _time
```

→ Attacker tương tác với web shell **`b374k.php`** bằng trình duyệt thông thường.

**Bước 3 — Đếm request tới web shell:**

```spl
index=web-alert 171.251.232.40 b374k.php
| table _time method status clientip useragent uri_path
| sort + _time
```

**Kết luận:** ✅ **True Positive**. Câu hỏi cho L2: brute force Hydra có thành công không? Web shell được upload bằng cách nào? Attacker đã chạy lệnh gì qua web shell?

### Câu hỏi

**Q1: What time did the brute-force activity using Hydra begin?**
> **Đáp án:** `2025-09-14 21:20:27`

**Q2: Which user agent did the attacker use when interacting with the web shell?**
> **Đáp án:** `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36`

**Q3: What was the number of requests made by the attacker to the server via the web shell?**
> **Đáp án:** `4`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Số lần login thất bại vào john.smith | `500` |
| 2 | Thời lượng brute force (phút) | `9` |
| 2 | User mà attacker leo thang lên | `root` |
| 2 | Tài khoản persistence | `system-utm` |
| 3 | ProcessId tạo task | `5816` |
| 3 | Parent process | `cmd.exe` |
| 3 | Local group bị enumerate | `Administrators` |
| 3 | Workstation attacker đăng nhập từ đó | `Dev-QA-Server` |
| 4 | Thời điểm bắt đầu brute force Hydra | `2025-09-14 21:20:27` |
| 4 | User-Agent khi dùng web shell | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36` |
| 4 | Số request qua web shell | `4` |
