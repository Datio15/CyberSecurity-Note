# Elastic Stack: The Basics — TryHackMe Write-up

> **Room:** [Elastic Stack: The Basics](https://tryhackme.com/room/investigatingwithelk101) · **Module:** Core SOC Solutions · **Độ khó:** Medium
>
> **Mục tiêu:** Hiểu các thành phần của Elastic Stack (ELK), dùng tab **Discover**, viết truy vấn **KQL**, tạo **visualization** và **dashboard** để điều tra log VPN.

---

## Mục lục

- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Elastic Stack Overview](#task-2--elastic-stack-overview)
- [Task 3 — Lab Connection](#task-3--lab-connection)
- [Task 4 — Discover Tab](#task-4--discover-tab)
- [Task 5 — KQL Overview](#task-5--kql-overview)
- [Task 6 — Creating Visualizations](#task-6--creating-visualizations)
- [Task 7 — Creating Dashboards](#task-7--creating-dashboards)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 1 — Introduction

**ELK** = **Elasticsearch + Logstash + Kibana** (thêm **Beats** thành *Elastic Stack*). Về bản chất ELK không phải SIEM truyền thống, nhưng nhờ khả năng tìm kiếm và trực quan hoá mạnh nên nhiều SOC dùng nó như một SIEM.

---

## Task 2 — Elastic Stack Overview

```text
 Beats ──► Logstash ──► Elasticsearch ◄── Kibana
 (ship)    (xử lý)       (lưu + search)    (giao diện)
```

| Thành phần | Vai trò |
| :--- | :--- |
| **Beats** | "Shipper" nhẹ, mỗi loại một nhiệm vụ. Vd: **Winlogbeat** (Windows Event Log), **Packetbeat** (network traffic), Filebeat (file log) |
| **Logstash** | Xử lý dữ liệu, gồm 3 phần: **Input** (nguồn vào) → **Filter** (chuẩn hoá, biến đổi) → **Output** (đẩy tới Elasticsearch, file...) |
| **Elasticsearch** | Search & analytics engine, lưu dữ liệu dạng **JSON document**, có RESTful API |
| **Kibana** | Web UI để tìm kiếm, phân tích, tạo visualization và dashboard |

### Câu hỏi

**Q1: Logstash is used to visualize the data. (yay/nay)**
> **Đáp án:** `nay` — Logstash xử lý dữ liệu; Kibana mới là công cụ trực quan hoá.

**Q2: Elasticstash supports all data formats apart from JSON. (yay/nay)**
> **Đáp án:** `nay` — Elasticsearch lưu dữ liệu dạng JSON.

---

## Task 3 — Lab Connection

Start Machine → truy cập `http://MACHINE_IP` → đăng nhập bằng thông tin room cung cấp (`Analyst / analyst123`).

---

## Task 4 — Discover Tab

| Thành phần | Chức năng |
| :--- | :--- |
| **Logs** | Mỗi dòng là 1 event; mở rộng để xem toàn bộ field |
| **Fields pane** (trái) | Danh sách field; bấm vào field để xem **top 5 giá trị**. Nút `+` = lọc **lấy** giá trị, `-` = **loại** giá trị |
| **Index pattern** | Chọn index cần xem (vd: `vpn_connections`) |
| **Search bar** | Nhập truy vấn KQL |
| **Time filter** | Chọn khoảng thời gian |
| **Timeline chart** | Biểu đồ số event theo thời gian; bấm vào cột để zoom vào thời điểm đó (tìm **spike**) |
| **Add filter** | Tạo filter không cần gõ query |
| **Create table** | Chọn field làm cột để xem gọn hơn, có thể lưu lại |

### Câu hỏi

**Q1: Select the index vpn_connections and filter from 31st December 2021 to 2nd Feb 2022. How many hits are returned?**
> Chọn index `vpn_connections` → Time filter: *Dec 31, 2021 → Feb 2, 2022* → Refresh.
>
> **Đáp án:** `2861`

**Q2: Which IP address has the max number of connections?** *(field `Source_ip` → top value)*
> **Đáp án:** `238.163.231.224`

**Q3: Which user is responsible for max traffic?** *(field `UserName` → top value)*
> **Đáp án:** `james`

**Q4: Apply Filter on UserName Emanda; which SourceIP has max hits?**
> **Đáp án:** `107.14.1.247`

**Q5: On 11th Jan, which IP caused the spike observed in the time chart?** *(bỏ filter Emanda → bấm vào cột 11/1 trên timeline → xem top `Source_ip`)*
> **Đáp án:** `172.201.60.191`

**Q6: How many connections were observed from IP 238.163.231.224, excluding the New York state?**

```kql
Source_ip : "238.163.231.224" and not Source_State : "New York"
```
> **Đáp án:** `48`

**Q7: Create a table with the fields IP, UserName, Source_Country and save.** → *No answer needed*

---

## Task 5 — KQL Overview

**KQL (Kibana Query Language)** có 2 kiểu tìm kiếm:

### 1. Free text search

```kql
United States          # tìm từ khoá ở mọi field
United*                # wildcard — KQL khớp nguyên từ, nên "United" không khớp "United States"
```

### 2. Field-based search: `FIELD : VALUE`

```kql
Source_ip : 238.163.231.224 and UserName : Suleman
```

### Toán tử logic

```kql
"United States" or "England"
"United States" and "Virginia"
"United States" and not ("Florida")
@timestamp > "2022-01-01T00:00:00.000Z"
```

### Câu hỏi

**Q1: Create a search query to filter out the logs from Source_Country as the United States and show logs from User James or Albert. How many records were returned?**

```kql
Source_Country : "United States" and (UserName : "James" or UserName : "Albert")
```
> **Đáp án:** `161`

**Q2: As User Johny Brown was terminated on 1st January 2022, create a search query to determine how many times a VPN connection was observed after his termination.**

```kql
UserName : "Johny Brown" and @timestamp > "2022-01-01T00:00:00.000Z"
```
> **Đáp án:** `1`

> 💡 Đây là dấu hiệu **tài khoản của nhân viên đã nghỉ việc vẫn được dùng** — một IOC kinh điển trong điều tra insider threat / credential bị lộ.

---

## Task 6 — Creating Visualizations

- Từ Discover: bấm vào một field → **Visualize**.
- Chọn loại biểu đồ: **table, pie, bar**...
- Kéo thả nhiều field để tương quan (vd: `Source_Country` vs `Source_ip`).
- **Save** → đặt tên, mô tả → chọn dashboard → **Save and add to library**.

### Câu hỏi

**Q1: Which user was observed with the greatest number of failed attempts?**
> Visualize field `UserName` → chuyển sang dạng **table** → Rows: `UserName`, Columns: `action` → sắp xếp theo `failed`.
>
> **Đáp án:** `Simon`

**Q2: How many wrong VPN connection attempts were observed in January?**
> Trục ngang: `action`, chia theo `@timestamp`, trục dọc: `count()`.
>
> **Đáp án:** `274`

---

## Task 7 — Creating Dashboards

1. Tab **Dashboard** → **Create dashboard**.
2. **Add from Library** → chọn visualization / saved search đã lưu.
3. Sắp xếp, đổi kích thước panel → **Save**.

**Q: Create the dashboard containing the available visualizations.** → *No answer needed*

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Logstash dùng để visualize? | `nay` |
| 2 | Hỗ trợ mọi định dạng trừ JSON? | `nay` |
| 4 | Số hit (31/12/2021 – 2/2/2022) | `2861` |
| 4 | IP nhiều kết nối nhất | `238.163.231.224` |
| 4 | User nhiều traffic nhất | `james` |
| 4 | SourceIP nhiều nhất của Emanda | `107.14.1.247` |
| 4 | IP gây spike ngày 11/1 | `172.201.60.191` |
| 4 | Kết nối từ 238.163.231.224 ngoài New York | `48` |
| 5 | US + (James hoặc Albert) | `161` |
| 5 | Kết nối của Johny Brown sau khi nghỉ việc | `1` |
| 6 | User nhiều lần thất bại nhất | `Simon` |
| 6 | Số kết nối thất bại tháng 1 | `274` |
