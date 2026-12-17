# Alert Triage With Elastic — TryHackMe Write-up

> **Room:** [Alert Triage With Elastic](https://tryhackme.com/room/alerttriagewithelastic) · **Module:** SIEM Triage for SOC · **Độ khó:** Medium
>
> **Mục tiêu:** Dùng **Kibana** để triage alert, phân tích hoạt động đáng ngờ trên **IIS web server** và **Windows server** của khách hàng SomeCorp, tìm IOC và **tương quan event giữa nhiều nguồn log** để dựng lại vụ xâm nhập.

---

## Mục lục

- [Task 2 — Scenario Briefing](#task-2--scenario-briefing)
- [Task 3 — Investigating Web Attacks](#task-3--investigating-web-attacks)
- [Task 4 — Uncovering Account Activity](#task-4--uncovering-account-activity)
- [Task 5 — Exposing Command Execution](#task-5--exposing-command-execution)
- [Timeline tấn công](#timeline-tấn-công)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 2 — Scenario Briefing

Bạn là SOC analyst của MSSP, nhận alert liên quan tới hạ tầng của **SomeCorp**: một **IIS web server (Exchange)** và một Windows server `winserv2019.some.corp`. Log gồm index `weblogs` (IIS) và log Windows (Security, Sysmon, PowerShell).

> Mẹo Kibana: đặt time range bao toàn bộ dữ liệu trước khi đếm.

**Q1: How many logs are available for analysis within the entire time range?**
> **Đáp án:** `1467`

**Q2: What is the field value for the client.ip in the weblogs index?**
> **Đáp án:** `203.0.113.55`

---

## Task 3 — Investigating Web Attacks

Request tới `proxyLogon.ecp` là dấu hiệu khai thác **ProxyLogon** (chuỗi lỗ hổng Exchange, CVE-2021-26855 & đồng bọn) — cho phép attacker vượt xác thực và **ghi web shell** lên server.

**Q1: How many POST requests did the IP address 203.0.113.55 make to proxyLogon.ecp?**

```kql
_index : weblogs and client.ip : 203.0.113.55 and http.request.method : POST
```
> **Đáp án:** `3`

**Q2: Which user.agent paired with the IP address 203.0.113.55 made the POST requests?**
> **Đáp án:** `python-requests/2.25.1` → request được gửi bằng **script Python**, không phải trình duyệt.

**Q3: How many logs contain the cmd= query parameter in the url.path field?**

```kql
_index : weblogs and client.ip : 203.0.113.55 and http.request.method : GET and cmd=
```
> **Đáp án:** `20` → attacker gửi lệnh qua tham số `cmd=` tới **web shell `errorEE.aspx`**.

**Q4: Which command was run utilizing errorEE.aspx on Jul 20, 2025 @ 04:45:50.000?**

```kql
_index : weblogs and client.ip : 203.0.113.55 and http.request.method : GET and errorEE.aspx
```
> **Đáp án:** `hostname`

---

## Task 4 — Uncovering Account Activity

**Q1: What is the winlog.record_id of the Administrator 4624 logon event?**

```kql
@timestamp >= "2025-07-20T05:11:22" and winlog.event_id : 4624
  and host.name : winserv2019.some.corp
  and winlog.event_data.TargetUserName : "Administrator"
```
> **Đáp án:** `17166`

**Q2: What is the process.pid of the Sysmon 1 event that occurred on Jul 20, 2025 @ 05:11:27.996?**

```kql
@timestamp >= "2025-07-20T05:11:27" and winlog.event_id : 1 and user.name : "Administrator"
```
> **Đáp án:** `964`
>
> ⚠️ Một write-up ghi `17166` cho câu này, nhưng đó là `record_id` của câu trước (lỗi copy). Đa số nguồn đều ra `964`.

**Q3: What is the winlog.event_id for the new user account being created?**

```kql
@timestamp >= "2025-07-20T05:13:10.000" and winlog.channel : Security
  and winlog.task : "User Account Management"
```
> **Đáp án:** `4720`

**Q4: What is the name of the new user account?**
> **Đáp án:** `svc_backup`

---

## Task 5 — Exposing Command Execution

**Q1: What command does the attacker use to add the new account to the "Remote Desktop Users" group?**
> **Đáp án:** `net localgroup "Remote Desktop Users" svc_backup /add` → cho phép đăng nhập qua **RDP**.

**Q2: What is the winlog.record_id of the 4732 Security event when the attacker adds the user to the Administrator group?**

```kql
@timestamp >= "2025-07-20T05:13:15" and winlog.event_id : 4732
```
> **Đáp án:** `17254` → `svc_backup` cũng được thêm vào nhóm **Administrators**.

**Q3: What PowerShell command did the attacker run on Jul 20, 2025 @ 05:16:14.628?**

```kql
@timestamp >= "2025-07-20T05:16:14" and event.module : powershell and event.code : 4104
```
> **Đáp án:** `net group "Domain Admins" /domain` → **enumerate** nhóm Domain Admins.

**Q4: What is the name of the archive that the attacker creates using the Rar.exe executable?**
> **Đáp án:** `finance_it_archive.rar` → **nén dữ liệu chuẩn bị exfiltrate**.

---

## Timeline tấn công

| Thời gian (20/07/2025) | Sự kiện | ATT&CK |
| :--- | :--- | :--- |
| trước 04:45 | `203.0.113.55` gửi 3 POST tới `proxyLogon.ecp` bằng `python-requests` | Initial Access — Exploit Public-Facing Application (T1190) |
| 04:45:50 | Chạy `hostname` qua web shell `errorEE.aspx?cmd=` (20 lệnh) | Persistence — Web Shell (T1505.003) |
| 05:11 | Administrator đăng nhập (4624) vào `winserv2019` | Valid Accounts (T1078) |
| 05:13 | Tạo tài khoản `svc_backup` (4720) | Create Account (T1136) |
| 05:13 | Thêm vào **Remote Desktop Users** và **Administrators** (4732) | Account Manipulation (T1098) |
| 05:16 | `net group "Domain Admins" /domain` | Discovery — Permission Groups (T1069) |
| sau 05:16 | `Rar.exe` tạo `finance_it_archive.rar` | Collection — Archive Collected Data (T1560) |

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Tổng số log | `1467` |
| 2 | client.ip trong weblogs | `203.0.113.55` |
| 3 | Số POST tới proxyLogon.ecp | `3` |
| 3 | User agent | `python-requests/2.25.1` |
| 3 | Số log chứa `cmd=` | `20` |
| 3 | Lệnh chạy lúc 04:45:50 | `hostname` |
| 4 | record_id của logon 4624 | `17166` |
| 4 | process.pid của Sysmon 1 | `964` |
| 4 | Event ID tạo user | `4720` |
| 4 | Tên user mới | `svc_backup` |
| 5 | Lệnh thêm vào Remote Desktop Users | `net localgroup "Remote Desktop Users" svc_backup /add` |
| 5 | record_id của event 4732 | `17254` |
| 5 | Lệnh PowerShell lúc 05:16:14 | `net group "Domain Admins" /domain` |
| 5 | Tên file nén | `finance_it_archive.rar` |
