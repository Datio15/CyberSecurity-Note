# SIEM Triage for SOC — TryHackMe (SOC Level 1)

> Module thực hành dùng SIEM (Splunk & Elastic) để phát hiện dấu hiệu tấn công sớm, triage alert và tương quan log để dựng timeline sự cố.

| # | Room | Loại | Nội dung chính | Write-up |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Log Analysis with SIEM | Walkthrough | Lợi ích của SIEM, nguồn log, time pitfalls, normalisation; phân tích log Windows / Linux / Web | [Log-Analysis-with-SIEM.md](./Log-Analysis-with-SIEM.md) |
| 2 | Alert Triage With Splunk | Walkthrough | Triage 3 alert: SSH brute force (Linux), scheduled task persistence (Windows), web shell | [Alert-Triage-With-Splunk.md](./Alert-Triage-With-Splunk.md) |
| 3 | Alert Triage With Elastic | Walkthrough | Điều tra tấn công ProxyLogon vào IIS, web shell, tạo tài khoản, thu thập dữ liệu trên Kibana | [Alert-Triage-With-Elastic.md](./Alert-Triage-With-Elastic.md) |
| 4 | ItsyBitsy | Challenge | Điều tra C2 qua pastebin.com trong log HTTP bằng Kibana | [ItsyBitsy.md](./ItsyBitsy.md) |
| 5 | Benign | Challenge | Điều tra host HR bị xâm nhập qua Event ID 4688 trên Splunk | [Benign.md](./Benign.md) |

## Quy trình triage alert (áp dụng cho mọi room)

```text
1. Đọc kỹ alert   → Alert name, thời gian, host, user, IP nguồn/đích
2. Ngữ cảnh       → Host là server hay workstation? User thuộc phòng ban nào? Giờ làm việc?
3. Truy vấn SIEM  → Tìm các event liên quan quanh thời điểm alert
4. Tương quan     → Ghép log từ nhiều nguồn (network ↔ host ↔ web) thành timeline
5. Kết luận       → True Positive / False Positive
6. Hành động      → TP: escalate L2 kèm bằng chứng · FP: ghi chú và đề xuất tune rule
```

## Event ID / dấu hiệu hay gặp

| Nguồn | ID / dấu hiệu | Ý nghĩa |
| :--- | :--- | :--- |
| Sysmon | `1` / `3` / `11` / `13` | Process create / Network connect / File create / Registry value set |
| Security | `4624` / `4625` | Đăng nhập thành công / thất bại |
| Security | `4688` | Tạo process mới |
| Security | `4698` | Tạo scheduled task |
| Security | `4720` / `4722` | Tạo / kích hoạt tài khoản |
| Security | `4732` | Thêm thành viên vào local group |
| System | `7045` / `7036` | Tạo service / service đổi trạng thái |
| PowerShell | `4104` | Script block logging |
| Linux | `/var/log/auth.log` | `Failed password`, `Accepted password`, `sudo`, `useradd` |
| Web | access log | Nhiều `POST /wp-login.php` → brute force; request tới file `.php/.aspx` lạ → web shell |
