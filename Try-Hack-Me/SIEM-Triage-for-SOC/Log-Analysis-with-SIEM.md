# Log Analysis with SIEM — TryHackMe Write-up

> **Room:** [Log Analysis with SIEM](https://tryhackme.com/room/loganalysiswithsiem) · **Module:** SIEM Triage for SOC · **SIEM dùng trong lab:** Splunk
>
> **Mục tiêu:** Hiểu các nguồn dữ liệu được đưa vào SIEM, tầm quan trọng của correlation, giá trị của log Windows / Linux / Web / Network trong điều tra và thực hành phân tích hành vi độc hại.

---

## Mục lục

- [Task 2 — Benefits of SIEM for Analysts](#task-2--benefits-of-siem-for-analysts)
- [Task 3 — Log Sources Overview](#task-3--log-sources-overview)
- [Task 4 — Windows Logs](#task-4--windows-logs)
- [Task 5 — Linux Logs](#task-5--linux-logs)
- [Task 6 — Web Application Logs](#task-6--web-application-logs)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 2 — Benefits of SIEM for Analysts

| Lợi ích | Giải thích |
| :--- | :--- |
| **Centralisation** | Gom log từ mọi nơi (network, cloud, identity provider, endpoint...) về **một chỗ**. Ví dụ: analyst Ted có SIEM thì điều tra 2 alert trên cùng một giao diện; Emily không có SIEM phải đăng nhập lần lượt vào IPS, EDR... |
| **Correlation** | **Liên kết các event rời rạc** thành bức tranh đầy đủ. Vd: IDS chỉ báo IP đang scan mạng nội bộ → tương quan với Windows Event Log / Sysmon để biết **ai, trên máy nào, dùng tool gì** |
| **Historical Events** | Tra lại dữ liệu quá khứ. Vd: alert đăng nhập từ vị trí lạ → xem trước đây user đã từng đăng nhập từ đó chưa |

**Q1: What is the process of linking data from multiple sources to identify relationships between individual events called?**
> **Đáp án:** `Correlation`

**Q2: What is the process of collecting and storing log data from multiple systems and sources into a single, unified location for easier analysis called?**
> **Đáp án:** `Centralisation`

---

## Task 3 — Log Sources Overview

| Nguồn | Từ đâu | Giá trị |
| :--- | :--- | :--- |
| **Host-based** | Workstation, server (web, SQL, DNS...) | Hầu như mọi cuộc tấn công đều chạm tới host |
| **Network-based** | Firewall, router, IDS/IPS | Thấy các thiết bị giao tiếp với nhau thế nào |
| **Web-based** | Web application | Lỗ hổng web là cửa ngõ xâm nhập phổ biến |

### Time pitfalls (bẫy múi giờ)

Log có thể ghi theo UTC, giờ địa phương, hoặc **không có timezone**. Vd: bạn ở **UTC-2**, còn Splunk chuẩn hoá về **UTC+2** → cùng một thời điểm, giờ trong Splunk sẽ **lệch 4 tiếng** so với đồng hồ của bạn (5 PM của bạn = 9 PM trong Splunk). Đó **không phải** do log bị ingest trễ mà do cấu hình thời gian → luôn kiểm tra múi giờ khi dựng timeline.

### Normalisation

Log có nhiều định dạng (JSON, XML, plain text) với tên field khác nhau → SIEM **chuyển về một cấu trúc thống nhất** để dễ tìm kiếm, lọc và liên kết.

**Q1: What is the process of converting logs from different formats into a single format for easier analysis in a SIEM?**
> **Đáp án:** `Normalisation`

**Q2: Which log source type can be used to detect the execution of a malicious script?**
> **Đáp án:** `Host-Based`

---

## Task 4 — Windows Logs

Hai nguồn chính: **Sysmon** (phải cài thêm) và **WinEventLogs** (Security, System, Application + hơn 200 channel khác).

### Sysmon — ví dụ truy vấn

```spl
# PowerShell chạy lệnh encoded (Sysmon Event 1 = Process Create)
index=winenv EventCode=1 *powershell* AND *EncodedCommand*
| table _time ComputerName ParentUser ParentImage ParentCommandLine Image CommandLine

# Kết nối mạng đáng ngờ (Sysmon Event 3 = Network Connection)
index=winenv EventCode=3 ComputerName=WINHOST05
| table _time ComputerName Image SourceIp SourcePort DestinationIp DestinationPort Protocol
```

→ Trên `WINHOST05`, file `update_config.js` trong `C:\Users\Public` chạy → `cmd.exe` → PowerShell encoded; sau đó `PPn423.exe` trong Temp kết nối tới `83.222.191.2:9999`.

### Windows Security & System logs

```spl
# Tạo / kích hoạt tài khoản (persistence)
index=winenv EventCode=4720 OR EventCode=4722
| table _time EventCode ComputerName Subject_Account_Name Target_Account_Name New_Account_Account_Name Keywords

# Tạo / khởi động service (persistence hoặc privilege escalation)
index=winenv EventCode=7045 OR EventCode=7036 ComputerName=WINHOST05
| table _time EventCode ComputerName Service_Name Service_Account Service_File_Name Message
```

→ `ted-admin` tạo tài khoản backup; service **"User Updates"** chạy `RNSfnsjdf.exe` trong Temp dưới quyền **SYSTEM** → leo thang đặc quyền.

### Thực hành

**Kịch bản:** Alert kết nối mạng đáng ngờ qua **port 5678** trên host **WIN-105**. Index: `task4`.

**Q1: Which IP address was the connection established with?**

```spl
index=task4 ComputerName=WIN-105 DestinationPort=5678
| table _time User EventCode Image SourceIp SourcePort DestinationIp DestinationPort
```
> **Đáp án:** `10.10.114.80`

**Q2: Which process initiated this suspicious connection?**
> **Đáp án:** `SharePoInt.exe`
>
> ⚠️ Để ý: chữ **`I` viết hoa** thay cho chữ `i` — tên được ngụy trang giống `SharePoint.exe` hợp lệ. Một số write-up ghi `SharePoint.exe`; hãy copy đúng tên trong log của bạn.

**Q3: What is the MD5 hash of the malicious process from the previous question?**

```spl
index=task4 EventCode=1 Image="*SharePoInt.exe"
| table _time ComputerName User Image CommandLine Hashes
```
> **Đáp án:** `770D14FFA142F09730B415506249E7D1`

**Q4: What is the name of the scheduled task that was created on the system?**

```spl
index=task4 *schtasks /create*
```
> **Đáp án:** `Office365 Install`

---

## Task 5 — Linux Logs

| Log | Nội dung |
| :--- | :--- |
| `auth.log` | Xác thực: login SSH, `sudo`, `su`, failed login → brute force, leo thang đặc quyền |
| `syslog` | Sự kiện hệ thống: service restart, **cron job**, background process → persistence |

### Ví dụ truy vấn

```spl
# Đăng nhập SSH thành công / thất bại vào user ubuntu
index=linux source="auth.log" *ubuntu* process=sshd
| search "Accepted password" OR "Failed password"

# Dấu hiệu leo thang đặc quyền
index=linux source="auth.log" *su* | sort + _time

# Persistence qua cron chạy script / reverse shell
index=linux sourcetype=syslog ("CRON" OR "cron")
| search ("python" OR "perl" OR "ruby" OR ".sh" OR "bash" OR "nc")
```

→ Script `/tmp/pnr5433sw.sh` chạy qua cron mỗi 5 phút; reverse shell Perl kết nối tới `10.10.101.12:9999`.

### Thực hành

**Kịch bản:** Alert về persistence qua việc tạo user mới **`remote-ssh`** trên Ubuntu server. Index: `task5`.

**Q1: What was the timestamp of the remote-ssh account creation?** *(format: 2025-01-15 12:30:45)*

```spl
index=task5 useradd remote-ssh
```
> **Đáp án:** `2025-08-12 09:52:57`

**Q2: Which user successfully escalated their privileges to root prior to the action from the first question?**

```spl
index=task5 | search sudo
```
> **Đáp án:** `jack-brown`

**Q3: From which IP address did the user from the previous question successfully log in to the system?**

```spl
index=task5 | search jack-brown | search ssh
```
> **Đáp án:** `10.14.94.82`

**Q4: How many failed login attempts occurred prior to this successful login?**

```spl
index=task5 "Failed password for jack-brown"
```
> **Đáp án:** `4` *(bỏ qua các dòng "message repeated ... times")*

**Q5: Which port is the persistence mechanism configured to connect to?**

```spl
index=task5 *port*
```
> **Đáp án:** `7654`

---

## Task 6 — Web Application Logs

Access log của Apache/Nginx chứa dấu hiệu **scan, DDoS, tấn công web, web shell**; error log giúp hiểu các lỗi.

```spl
# Brute force WordPress: > 25 POST tới wp-login.php trong 5 phút
index=* method=POST uri_path="/wp-login.php"
| bin _time span=5m
| stats values(referer_domain) as referer_domain values(status) as status values(useragent) as UserAgent count by clientip _time
| where count > 25

# Web shell: request thành công tới file script/thực thi
index=* status=200 uri_path IN (*.php, *.phtm, *.asp, *.aspx, *.jsp, *.exe)
| stats values(method) as method values(uri) as uri values(clientip) as clientip count by referer_domain
| where count > 2

# DDoS: rất nhiều request bị 503 trong thời gian ngắn
index=* status=503
| bin _time span=10m
| stats count by clientip _time
| where count > 100000
```

### Thực hành

**Kịch bản:** Alert về lượng truy cập tăng đột biến trên web server.

**Q1: Which URI path had the highest number of requests?**
> **Đáp án:** `/wp-login.php`

**Q2: Which IP address was the source of the activity?**
> **Đáp án:** `10.10.243.134`

**Q3: How can this activity be classified?**
> **Đáp án:** `Brute Force`

**Q4: Which tool did the threat actor use?** *(xem User-Agent)*
> **Đáp án:** `WPScan`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Liên kết dữ liệu nhiều nguồn | `Correlation` |
| 2 | Thu thập và lưu log về một nơi | `Centralisation` |
| 3 | Chuyển log về một định dạng | `Normalisation` |
| 3 | Loại log phát hiện script độc hại | `Host-Based` |
| 4 | IP được kết nối tới | `10.10.114.80` |
| 4 | Process khởi tạo kết nối | `SharePoInt.exe` |
| 4 | MD5 của process | `770D14FFA142F09730B415506249E7D1` |
| 4 | Tên scheduled task | `Office365 Install` |
| 5 | Thời điểm tạo remote-ssh | `2025-08-12 09:52:57` |
| 5 | User leo thang lên root | `jack-brown` |
| 5 | IP đăng nhập của user đó | `10.14.94.82` |
| 5 | Số lần đăng nhập thất bại trước đó | `4` |
| 5 | Port của cơ chế persistence | `7654` |
| 6 | URI nhiều request nhất | `/wp-login.php` |
| 6 | IP nguồn | `10.10.243.134` |
| 6 | Phân loại | `Brute Force` |
| 6 | Tool được dùng | `WPScan` |
