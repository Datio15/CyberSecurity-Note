# ItsyBitsy — TryHackMe Write-up

> **Room:** [ItsyBitsy](https://tryhackme.com/room/itsybitsy) · **Module:** SIEM Triage for SOC · **Loại:** Challenge · **Độ khó:** Medium · **Thời gian:** ~30 phút
>
> **Mục tiêu:** Vận dụng kiến thức ELK để điều tra một alert **C2 communication** chỉ với log kết nối HTTP trong Kibana.

---

## Kịch bản

Trong lúc giám sát, analyst John thấy alert IDS về **kết nối C2 tiềm năng** từ user **Browne** (phòng **HR**). Một file chứa pattern độc hại `THM:{ ________ }` đã bị truy cập. Log kết nối HTTP trong **một tuần** đã được đưa vào index **`connection_logs`** trong Kibana.

**Nhiệm vụ:** tìm link C2 và nội dung file.

Đăng nhập Kibana bằng thông tin room cung cấp → tab **Discover** → index `connection_logs`.

---

## Điều tra & câu hỏi

### Q1: How many events were returned for the month of March 2022?

Đặt time filter **1/3/2022 → 31/3/2022**, hoặc dùng KQL:

```kql
@timestamp >= "2022-03-01T00:00:00Z" and @timestamp < "2022-04-01T00:00:00Z"
```

> **Đáp án:** `1482`

### Q2: What is the IP associated with the suspected user in the logs?

Tìm `Browne` không có kết quả trực tiếp. Xem field **`source_ip`** → chỉ có **2 IP**:
- `192.166.65.52` chiếm ~**99.6%** traffic → hoạt động bình thường.
- `192.166.65.54` chỉ ~**0.4%** → ít nhưng truy cập **pastebin.com** qua port 80 → đáng ngờ.

> ⚠️ Bẫy: IP có **nhiều** traffic nhất **không phải** đáp án. Traffic C2 thường **ít và lén lút**.

> **Đáp án:** `192.166.65.54`

### Q3: The user's machine used a legit windows binary to download a file from the C2 server. What is the name of the binary?

```kql
source_ip : "192.166.65.54" and method : "GET"
```

Xem field **`user_agent`** → là **BITS** (Background Intelligent Transfer Service) — một **LOLBin** hợp lệ của Windows hay bị lạm dụng để tải payload.

> **Đáp án:** `bitsadmin`

### Q4: The infected machine connected with a famous filesharing site in this period, which also acts as a C2 server used by the malware authors to communicate. What is the name of the filesharing site?

Xem field **`host`**.

> **Đáp án:** `pastebin.com`

### Q5: What is the full URL of the C2 to which the infected host is connected?

Ghép field **`host`** + **`uri`** (`/yTg0Ah6a`).

> **Đáp án:** `pastebin.com/yTg0Ah6a`

### Q6: A file was accessed on the filesharing site. What is the name of the file accessed?

Mở `https://pastebin.com/yTg0Ah6a` → thấy tên file và nội dung.

> **Đáp án:** `secret.txt`

### Q7: The file contains a secret code with the format THM{_____}.

> **Đáp án:** `THM{SECRET__CODE}`

---

## Bài học

- **Living off the Land:** attacker dùng binary hợp lệ (`bitsadmin`) để qua mặt AV → cần giám sát **User-Agent** và hành vi, không chỉ hash.
- **Dịch vụ hợp pháp làm C2:** pastebin, GitHub, Google Drive... khó bị chặn vì là domain uy tín.
- **Đừng chỉ nhìn top talker:** traffic C2 thường chiếm tỉ lệ rất nhỏ.

## Tổng hợp đáp án

| # | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 1 | Số event tháng 3/2022 | `1482` |
| 2 | IP của user nghi ngờ | `192.166.65.54` |
| 3 | Binary Windows dùng để tải file | `bitsadmin` |
| 4 | Trang chia sẻ file làm C2 | `pastebin.com` |
| 5 | URL C2 đầy đủ | `pastebin.com/yTg0Ah6a` |
| 6 | Tên file bị truy cập | `secret.txt` |
| 7 | Secret code | `THM{SECRET__CODE}` |
