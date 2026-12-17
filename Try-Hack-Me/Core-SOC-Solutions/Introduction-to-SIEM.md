# Introduction to SIEM — TryHackMe Write-up

> **Room:** [Introduction to SIEM](https://tryhackme.com/room/introtosiem) · **Module:** Core SOC Solutions · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu SIEM là gì, các loại nguồn log, vì sao log rời rạc không đủ, các tính năng chính của SIEM, cách ingest log và quy trình alert → phân tích.

---

## Mục lục

- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Logs Everywhere, Answers Nowhere](#task-2--logs-everywhere-answers-nowhere)
- [Task 3 — Why SIEM?](#task-3--why-siem)
- [Task 4 — Log Sources and Log Ingestion](#task-4--log-sources-and-log-ingestion)
- [Task 5 — Alerting Process and Analysis](#task-5--alerting-process-and-analysis)
- [Task 6 — Lab Work](#task-6--lab-work)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 1 — Introduction

**SIEM** = **Security Information and Event Management**. Hệ thống **thu thập** log từ endpoint, thiết bị mạng, server..., **lưu trữ tập trung** và **tương quan (correlate)** để phát hiện mối đe doạ.

**Q: What does SIEM stand for?**
> **Đáp án:** `Security Information and Event Management system`

---

## Task 2 — Logs Everywhere, Answers Nowhere

### Hai loại nguồn log

| Loại | Ghi lại gì | Ví dụ |
| :--- | :--- | :--- |
| **Host-centric** | Sự kiện **trên từng thiết bị** | Đăng nhập, truy cập file, chạy PowerShell, thay đổi **registry**, process. Nguồn: Windows Event Logs, Sysmon, Osquery |
| **Network-centric** | **Giao tiếp giữa các thiết bị** / với Internet | Phiên SSH, web traffic, **VPN**, firewall, IDS/IPS |

### Vì sao log rời rạc là vấn đề?

- **Quá nhiều nguồn**, hàng trăm event/giây.
- **Không tập trung:** log nằm trên từng máy, phải SSH/RDP vào từng máy để xem.
- **Thiếu ngữ cảnh:** một event riêng lẻ trông vô hại, nhưng ghép lại mới thấy chuỗi tấn công (vd: lateral movement).
- **Không thể phân tích thủ công** với khối lượng lớn.
- **Định dạng khác nhau** giữa các thiết bị.

### Câu hỏi

**Q1: Is Registry-related activity host-centric or network-centric?**
> **Đáp án:** `host-centric`

**Q2: Is VPN related activity host-centric or network-centric?**
> **Đáp án:** `network-centric`

---

## Task 3 — Why SIEM?

### Tính năng chính của SIEM

| Tính năng | Mô tả |
| :--- | :--- |
| **Centralized log collection** | Gom log từ endpoint, server, firewall... qua agent hoặc API |
| **Normalization** | Parse log thô thành các field, đưa về **một định dạng thống nhất** |
| **Correlation** | Liên kết các event từ nhiều nguồn để thấy pattern. Vd: VPN login → truy cập file → chạy PowerShell → kết nối outbound |
| **Real-time alerting** | Rule có sẵn và rule tuỳ chỉnh sinh alert khi điều kiện khớp |
| **Dashboards & reporting** | Hiển thị alert nổi bật, failed login, số event ingest, rule bị trigger, top domain... |
| Khác | Tích hợp threat intel, lưu trữ dài hạn, tìm kiếm nâng cao |

**Q: Read the task above.** → *No answer needed*

---

## Task 4 — Log Sources and Log Ingestion

### Nguồn log phổ biến

**Windows:** xem bằng **Event Viewer**; mỗi loại sự kiện có một **Event ID** riêng.

**Linux:**

| Đường dẫn | Nội dung |
| :--- | :--- |
| `/var/log/httpd` | HTTP request/response và lỗi web server |
| `/var/log/cron` | Sự kiện cron job |
| `/var/log/auth.log` hoặc `/var/log/secure` | Xác thực (login, sudo) |
| `/var/log/kern` | Sự kiện kernel |

**Web server (Apache):** thường ở `/var/log/apache` hoặc `/var/log/httpd`.

### Các cách đưa log vào SIEM

1. **Agent / Forwarder:** phần mềm nhẹ cài trên máy, đẩy log về SIEM (vd: **Splunk Universal Forwarder**).
2. **Syslog:** giao thức gửi log realtime từ server, firewall...
3. **Manual upload:** tải file log offline lên để phân tích (Splunk, ELK đều hỗ trợ).
4. **Port forwarding:** SIEM lắng nghe trên một port, thiết bị gửi log tới port đó.

**Q: In which location within a Linux environment are HTTP logs stored?**
> **Đáp án:** `/var/log/httpd`

---

## Task 5 — Alerting Process and Analysis

### Correlation rule

Là biểu thức logic do analyst viết để phát hiện mối đe doạ. Ví dụ:

| Điều kiện | Alert |
| :--- | :--- |
| 5 lần đăng nhập thất bại trong 10 giây | Multiple Failed Logins |
| Đăng nhập thành công sau nhiều lần thất bại | Brute Force |
| Cắm USB | USB Access |
| Traffic outbound > 25 MB | Potential Data Exfiltration |

### Use case

```text
# Use case 1 — Xoá log để che dấu vết
If Log source is WinEventLog AND EventID is 104 → Trigger "Event Log Cleared"

# Use case 2 — Thực thi lệnh đáng ngờ (recon sau khi xâm nhập)
If Log Source is WinEventLog AND EventCode is 4688 AND NewProcessName contains "whoami"
   → Trigger "WHOAMI Command Detected"
```

| Event ID | Ý nghĩa |
| :--- | :--- |
| `104` | Event log bị xoá (System log) |
| `4688` | Tạo process mới (Security log) |

### Quy trình xử lý alert

1. **Alert được trigger** → xem các event liên quan, rule nào đã khớp.
2. **Kết luận:**
   - **False Positive** → **tune rule** để giảm nhiễu.
   - **True Positive** → điều tra sâu hơn, liên hệ chủ tài sản, **isolate host**, **block IP** đáng ngờ.

### Câu hỏi

**Q1: Which Event ID is generated when event logs are removed?**
> **Đáp án:** `104`

**Q2: What type of alert may require tuning?**
> **Đáp án:** `False Positive`

---

## Task 6 — Lab Work

Bấm **View Site** để mở dashboard SIEM mô phỏng.

**Các bước:**
1. Bấm **Start Suspicious Activity** → một alert xuất hiện.
2. Mở event log của process bị gắn cờ, đọc cột **UserName** và **HostName**.
3. Mở dòng event để xem **rule** đã khớp. Rule này kiểm tra process name có chứa `miner` hoặc `crypt` không (phát hiện **cryptominer**).
4. Vào **Go to Analysis / Action** → chọn True/False Positive → nhận flag.

**Q1: After clicking on the Start Suspicious Activity button, which process caused the alert?**
> **Đáp án:** `cudominer.exe`

**Q2: Find the event that caused the alert, which user was responsible for the process execution?**
> **Đáp án:** `Chris`

**Q3: What is the hostname of the suspect user?**
> **Đáp án:** `HR_02`

**Q4: Examine the rule and the suspicious process; which term matched the rule that caused the alert?**
> **Đáp án:** `miner`

**Q5: Which option best represents the event? (False-Positive / True-Positive)**
> **Đáp án:** `True-Positive` — một máy HR chạy phần mềm đào coin là hoạt động trái phép.

**Q6: Selecting the right ACTION will display the FLAG. What is the FLAG?**
> **Đáp án:** `THM{000_SIEM_INTRO}`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 1 | SIEM là viết tắt của | `Security Information and Event Management system` |
| 2 | Registry activity | `host-centric` |
| 2 | VPN activity | `network-centric` |
| 4 | Nơi lưu HTTP log trên Linux | `/var/log/httpd` |
| 5 | Event ID khi xoá event log | `104` |
| 5 | Loại alert cần tune | `False Positive` |
| 6 | Process gây ra alert | `cudominer.exe` |
| 6 | User chạy process | `Chris` |
| 6 | Hostname | `HR_02` |
| 6 | Từ khoá khớp rule | `miner` |
| 6 | Phân loại | `True-Positive` |
| 6 | Flag | `THM{000_SIEM_INTRO}` |
