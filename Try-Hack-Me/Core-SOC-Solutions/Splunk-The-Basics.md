# Splunk: The Basics — TryHackMe Write-up

> **Room:** [Splunk: The Basics](https://tryhackme.com/room/splunk101) · **Module:** Core SOC Solutions · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu các thành phần của Splunk, làm quen giao diện, ingest log (VPN logs) và viết các câu truy vấn SPL cơ bản.

---

## Mục lục

- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Connect with the Lab](#task-2--connect-with-the-lab)
- [Task 3 — Splunk Components](#task-3--splunk-components)
- [Task 4 — Navigating Splunk](#task-4--navigating-splunk)
- [Task 5 — Adding Data](#task-5--adding-data)
- [SPL cheat sheet](#spl-cheat-sheet)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 1 — Introduction

**Splunk** là một trong những SIEM phổ biến nhất: thu thập, phân tích và tương quan log từ mạng và máy móc **theo thời gian thực**.

Nên học trước: room *Introduction to SIEM*.

---

## Task 2 — Connect with the Lab

Bấm **Start Machine**, đợi 3–5 phút rồi truy cập `http://MACHINE_IP` từ AttackBox hoặc qua VPN.

---

## Task 3 — Splunk Components

```text
 Endpoint (Forwarder) ──► Indexer ──► Search Head (Search & Reporting, SPL)
```

| Thành phần | Vai trò |
| :--- | :--- |
| **Forwarder** | Agent nhẹ cài trên endpoint. **Thu thập dữ liệu và gửi về Splunk**, gần như không ảnh hưởng hiệu năng. Nguồn: web server, Windows Event Log, PowerShell, Sysmon, log Linux, database... |
| **Indexer** | Xử lý dữ liệu từ forwarder: **parse, normalize thành cặp field=value**, phân loại và lưu thành **event** để tìm kiếm |
| **Search Head** | Nơi người dùng tìm kiếm (trong app **Search & Reporting**) bằng **SPL — Search Processing Language**. Request gửi tới indexer, kết quả trả về dạng field-value |

**Q: Which component is used to collect and send data over the Splunk instance?**
> **Đáp án:** `Forwarder`

---

## Task 4 — Navigating Splunk

| Khu vực | Chức năng |
| :--- | :--- |
| **Splunk Bar** (thanh trên cùng) | *Messages* (thông báo hệ thống), *Settings* (cấu hình), *Activity* (search job), *Help*, *Find*; chuyển đổi giữa các app |
| **Apps Panel** | Danh sách app đã cài. App mặc định: **Search & Reporting** |
| **Explore Splunk** | Lối tắt để **Add Data**, thêm app, đọc tài liệu |
| **Home Dashboard** | Mặc định trống; có thể chọn hoặc tạo dashboard riêng |

Trong **Add Data** có 3 lựa chọn: **Upload** (tải file lên), **Monitor** (theo dõi file, port, script...), **Forward** (nhận dữ liệu từ forwarder).

**Q: In the Add Data tab, which option is used to collect data from files and ports?**
> **Đáp án:** `Monitor`

---

## Task 5 — Adding Data

Thực hành ingest file **VPN logs** (tải ở nút *Download Task Files*; trên AttackBox ở `/root/Rooms/SplunkBasic/`).

### 5 bước Upload dữ liệu

1. **Select Source** — chọn file log.
2. **Select Source Type** — chọn định dạng, ở đây là `_json`.
3. **Input Settings** — Host field value: `VPN_Connections`; tạo **index mới** tên `VPN_Logs`.
4. **Review** — kiểm tra lại.
5. **Done** → **Start Searching**.

### Câu hỏi

**Q1: Upload the data attached to this task and create an index "VPN_Logs". How many events are present in the log file?**

```spl
index="vpn_logs"
```
> **Đáp án:** `2862`

**Q2: How many log events are captured by the user Maleena?**

```spl
index="vpn_logs" sourcetype="_json" UserName="Maleena"
```
> **Đáp án:** `60`

> 💡 Mẹo: bấm vào field `UserName` ở thanh bên trái → chọn giá trị `Maleena` để Splunk tự thêm filter.

**Q3: What is the username associated with IP 107.14.182.38?**

```spl
index="vpn_logs" Source_ip="107.14.182.38"
```
> **Đáp án:** `Smith`

**Q4: What is the number of events that originated from all countries except France?**

```spl
index="vpn_logs" Source_Country!="France"
```
> **Đáp án:** `2814`

**Q5: How many VPN events were associated with the IP 107.3.206.58?**

```spl
index="vpn_logs" Source_ip="107.3.206.58"
```
> **Đáp án:** `14`

---

## SPL cheat sheet

```spl
index=vpn_logs                                   # toàn bộ event của index
index=vpn_logs UserName="Maleena"                # lọc theo field
index=vpn_logs Source_Country!="France"          # loại trừ giá trị
index=vpn_logs UserName="James" OR UserName="Albert"
index=vpn_logs | stats count by UserName         # đếm theo user
index=vpn_logs | top limit=5 Source_ip           # top 5 IP
index=vpn_logs | table _time UserName Source_ip  # hiển thị dạng bảng
index=vpn_logs | sort - _time                    # sắp xếp mới nhất trước
```

> Lưu ý: tên index trong SPL **không phân biệt hoa thường** (`VPN_Logs` được lưu thành `vpn_logs`), nhưng **giá trị field thì có** trong một số trường hợp.

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 3 | Thành phần thu thập và gửi dữ liệu | `Forwarder` |
| 4 | Lựa chọn thu thập từ file và port | `Monitor` |
| 5 | Số event trong file | `2862` |
| 5 | Số event của Maleena | `60` |
| 5 | User của IP 107.14.182.38 | `Smith` |
| 5 | Số event ngoài France | `2814` |
| 5 | Số event của IP 107.3.206.58 | `14` |
