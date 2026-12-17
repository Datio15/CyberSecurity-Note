# Tcpdump: The Basics — TryHackMe Write-up

> **Room:** [Tcpdump: The Basics](https://tryhackme.com/room/tcpdump) · **Độ khó:** Easy · **Thời gian:** ~60 phút · **Loại:** Premium
>
> **Mục tiêu:** Học cách dùng `tcpdump` để **bắt (capture)**, **lưu (save)**, **lọc (filter)** và **hiển thị (display)** gói tin ngay trên dòng lệnh.

---

## Mục lục

- [Task 1 — Giới thiệu](#task-1--giới-thiệu)
- [Task 2 — Bắt gói tin cơ bản](#task-2--bắt-gói-tin-cơ-bản-basic-packet-capture)
- [Task 3 — Biểu thức lọc](#task-3--biểu-thức-lọc-filtering-expressions)
- [Task 4 — Lọc nâng cao](#task-4--lọc-nâng-cao-advanced-filtering)
- [Task 5 — Hiển thị gói tin](#task-5--hiển-thị-gói-tin-displaying-packets)
- [Task 6 — Kết luận & Cheat Sheet](#task-6--kết-luận--cheat-sheet)

---

## Task 1 — Giới thiệu

**Tcpdump** là công cụ phân tích gói tin dạng dòng lệnh (CLI), ra đời từ năm 1988 tại Lawrence Berkeley National Laboratory. Nó dựa trên thư viện **`libpcap`** (trên Windows là bản port **`WinPcap` / `Npcap`**). Chính `libpcap` cũng là nền tảng của Wireshark, nên file `.pcap` tạo bởi tcpdump mở được bằng Wireshark và ngược lại.

**Tại sao cần học tcpdump khi đã có Wireshark?**
- Server thường **không có giao diện đồ hoạ** → chỉ có CLI.
- Nhẹ, có sẵn (hoặc dễ cài) trên hầu hết hệ Unix/Linux.
- Dễ dùng trong script, qua SSH, trên thiết bị tài nguyên thấp.

**Kiến thức yêu cầu trước:** mô hình TCP/IP, các giao thức cơ bản (ARP, ICMP, DNS, HTTP, TCP/UDP). Nên học trước room *Packets & Frames*, *Networking Core Protocols*.

> **Lưu ý:** Bắt gói tin cần quyền root → hầu hết lệnh live capture phải chạy với `sudo`. Đọc file `.pcap` có sẵn (`-r`) thì không cần.

Không có câu hỏi.

---

## Task 2 — Bắt gói tin cơ bản (Basic Packet Capture)

Cú pháp tổng quát:

```bash
tcpdump [tuỳ chọn] [biểu thức lọc]
```

### Chọn interface: `-i`

```bash
ip address show        # hoặc: ip a s — xem danh sách interface
sudo tcpdump -i eth0   # bắt trên interface eth0
sudo tcpdump -i any    # bắt trên TẤT CẢ interface
```

### Lưu ra file / đọc từ file: `-w` và `-r`

```bash
sudo tcpdump -i eth0 -w data.pcap   # ghi gói tin ra file (không in ra màn hình)
tcpdump -r data.pcap                # đọc lại file pcap đã lưu
```

### Giới hạn số gói tin: `-c`

```bash
sudo tcpdump -i eth0 -c 10   # dừng sau khi bắt được 10 gói
```

Nếu không có `-c`, tcpdump chạy tới khi bấm `Ctrl + C`.

### Không phân giải địa chỉ: `-n` và `-nn`

Mặc định tcpdump sẽ tra DNS để đổi IP → tên miền và đổi số port → tên dịch vụ (vd: `443` → `https`). Việc này chậm và tạo thêm traffic DNS.

| Tuỳ chọn | Tác dụng |
| :--- | :--- |
| `-n` | Không phân giải **IP → hostname** |
| `-nn` | Không phân giải cả **IP** lẫn **port** (`443` giữ nguyên là `443`) |

### Mức chi tiết: `-v`, `-vv`, `-vvv`

`-v` in thêm TTL, ID, tổng độ dài, IP options, checksum... Thêm `v` để chi tiết hơn.

### Tóm tắt

| Lệnh | Giải thích |
| :--- | :--- |
| `tcpdump -i INTERFACE` | Bắt gói tin trên interface chỉ định |
| `tcpdump -i any` | Bắt trên mọi interface |
| `tcpdump -w FILE` | Ghi gói tin ra file |
| `tcpdump -r FILE` | Đọc gói tin từ file |
| `tcpdump -c COUNT` | Bắt đúng COUNT gói rồi dừng |
| `tcpdump -n` | Không phân giải IP |
| `tcpdump -nn` | Không phân giải IP và port |
| `tcpdump -v` | In chi tiết hơn (`-vv`, `-vvv` càng chi tiết) |

### Câu hỏi

**Q: What option can you add to your command to display addresses only in numeric format?**

> **Đáp án:** `-n`

---

## Task 3 — Biểu thức lọc (Filtering Expressions)

Bắt tất cả gói tin sẽ rất nhiều nhiễu → dùng **biểu thức lọc** (cú pháp BPF / pcap-filter).

### Lọc theo host

```bash
sudo tcpdump host example.com -w http.pcap   # mọi gói đi tới / đến từ example.com
sudo tcpdump src host 192.168.1.10          # chỉ gói có NGUỒN là 192.168.1.10
sudo tcpdump dst host 192.168.1.10          # chỉ gói có ĐÍCH là 192.168.1.10
```

### Lọc theo port

```bash
sudo tcpdump -i eth0 port 53 -n      # traffic DNS
sudo tcpdump src port 80
sudo tcpdump dst port 443
```

### Lọc theo giao thức

Các từ khoá thường dùng: `ip`, `ip6`, `tcp`, `udp`, `icmp`, `arp`.

```bash
sudo tcpdump -i eth0 icmp -n   # vd: bắt gói ping / traceroute
```

### Toán tử logic

| Toán tử | Ví dụ | Ý nghĩa |
| :--- | :--- | :--- |
| `and` (`&&`) | `tcpdump host 1.1.1.1 and tcp` | Thoả **cả hai** điều kiện |
| `or` (`\|\|`) | `tcpdump udp or icmp` | Thoả **một trong hai** |
| `not` (`!`) | `tcpdump not tcp` | **Loại trừ** điều kiện |

> 💡 Khi biểu thức phức tạp có ngoặc, nên đặt trong dấu nháy đơn để shell không hiểu nhầm: `tcpdump 'host 10.0.0.1 and (port 80 or port 443)'`

### Tóm tắt

| Lệnh | Giải thích |
| :--- | :--- |
| `tcpdump host IP` / `host HOSTNAME` | Lọc theo IP hoặc tên host |
| `tcpdump src host IP` | Lọc theo host nguồn |
| `tcpdump dst host IP` | Lọc theo host đích |
| `tcpdump port PORT` | Lọc theo port |
| `tcpdump src port PORT` | Lọc theo port nguồn |
| `tcpdump dst port PORT` | Lọc theo port đích |
| `tcpdump PROTOCOL` | Lọc theo giao thức (`ip`, `ip6`, `icmp`, ...) |

### Câu hỏi

Phần thực hành dùng file `traffic.pcap` có sẵn trên máy lab. Mẹo: dùng `wc -l` để đếm số dòng = số gói tin.

**Q1: How many packets in `traffic.pcap` use the ICMP protocol?**

```bash
tcpdump -r traffic.pcap icmp -n | wc -l
```

> **Đáp án:** `26`

**Q2: What is the IP address of the host that asked for the MAC address of 192.168.124.137?**

ARP request có dạng `who-has 192.168.124.137 tell <IP người hỏi>`:

```bash
tcpdump -r traffic.pcap arp and host 192.168.124.137 -n
```

> **Đáp án:** `192.168.124.148`

**Q3: What hostname (subdomain) appears in the first DNS query?**

```bash
tcpdump -r traffic.pcap port 53 -n -c 1
```

> **Đáp án:** `mirrors.rockylinux.org`

---

## Task 4 — Lọc nâng cao (Advanced Filtering)

### Lọc theo độ dài gói tin

```bash
tcpdump greater 1000   # gói có độ dài >= 1000 byte
tcpdump less 100       # gói có độ dài <= 100 byte
```

### Ôn lại phép toán bit (bitwise)

| Phép | Ký hiệu | Quy tắc |
| :--- | :--- | :--- |
| AND | `&` | `1 & 1 = 1`, còn lại = `0` |
| OR | `\|` | Chỉ `0 \| 0 = 0`, còn lại = `1` |
| NOT | `!` | Đảo bit: `!1 = 0`, `!0 = 1` |

### Lọc theo byte trong header: `proto[expr:size]`

- `proto`: giao thức — `arp`, `ether`, `icmp`, `ip`, `ip6`, `tcp`, `udp`.
- `expr`: vị trí byte (offset, bắt đầu từ `0`).
- `size` *(tuỳ chọn)*: số byte cần lấy — `1`, `2` hoặc `4` (mặc định `1`).

Ví dụ:

```bash
# Gói có địa chỉ MAC đích là multicast (bit thấp nhất của byte đầu tiên = 1)
tcpdump 'ether[0] & 1 != 0'

# Gói IP có kèm IP Options (header IPv4 dài hơn 20 byte → 4 bit thấp của byte 0 > 5)
tcpdump 'ip[0] & 0xf != 5'
```

### Lọc theo cờ TCP (TCP flags)

Tcpdump cho phép tham chiếu trực tiếp trường cờ với `tcp[tcpflags]` và các hằng:
`tcp-syn`, `tcp-ack`, `tcp-fin`, `tcp-rst`, `tcp-push`, `tcp-urg`.

| Lệnh | Ý nghĩa |
| :--- | :--- |
| `tcpdump 'tcp[tcpflags] == tcp-syn'` | **Chỉ** có cờ SYN (không cờ nào khác) |
| `tcpdump 'tcp[tcpflags] & tcp-syn != 0'` | Có **ít nhất** cờ SYN |
| `tcpdump 'tcp[tcpflags] & (tcp-syn\|tcp-ack) != 0'` | Có SYN **hoặc** ACK |

> 💡 Phân biệt `==` (chính xác chỉ cờ đó) và `& ... != 0` (có cờ đó, có thể kèm cờ khác). Ví dụ: gói `SYN-ACK` khớp với `& tcp-syn != 0` nhưng **không** khớp với `== tcp-syn`.

**Ứng dụng thực tế (Blue Team):**
- Nhiều gói chỉ có `SYN` từ 1 IP tới nhiều port → dấu hiệu **SYN scan / port scan**.
- Nhiều gói `RST` → port đóng phản hồi scan, hoặc kết nối bị từ chối hàng loạt.

### Câu hỏi

**Q1: How many packets have only the TCP Reset (RST) flag set?**

```bash
tcpdump -r traffic.pcap 'tcp[tcpflags] == tcp-rst' -n | wc -l
```

> **Đáp án:** `57`

**Q2: What is the IP address of the host that sent packets larger than 15000 bytes?**

```bash
tcpdump -r traffic.pcap greater 15000 -n
```

> **Đáp án:** `185.117.80.53`

---

## Task 5 — Hiển thị gói tin (Displaying Packets)

Tcpdump có nhiều cách hiển thị nội dung gói tin:

| Tuỳ chọn | Tác dụng |
| :--- | :--- |
| `-q` | **Quick** — in ngắn gọn (thời gian, IP/port nguồn → đích, giao thức, độ dài) |
| `-e` | In thêm header tầng liên kết (**địa chỉ MAC** nguồn/đích, EtherType) |
| `-A` | In nội dung gói dạng **ASCII** — hữu ích để đọc HTTP, FTP, SMTP... dạng plaintext |
| `-xx` | In gói dạng **hex** (bao gồm cả header tầng liên kết) |
| `-X` | In cả **hex và ASCII** song song (giống pane Bytes của Wireshark) |

Ví dụ:

```bash
tcpdump -r TwoPackets.pcap -q
tcpdump -r TwoPackets.pcap -e
tcpdump -r TwoPackets.pcap -A
tcpdump -r TwoPackets.pcap -xx
tcpdump -r TwoPackets.pcap -X
```

> 💡 `-A` rất hữu ích khi soi traffic không mã hoá — có thể thấy cả username/password của các giao thức plaintext (HTTP Basic Auth, FTP, Telnet...).

### Câu hỏi

**Q: What is the MAC address of the host that sent an ARP request?**

Dùng `-e` để hiện MAC:

```bash
tcpdump -r traffic.pcap arp -n -e
```

Tìm dòng `Request who-has ...`, MAC nguồn là địa chỉ đứng đầu dòng.

> **Đáp án:** `52:54:00:7c:d3:5b`

---

## Task 6 — Kết luận & Cheat Sheet

Room đã giới thiệu các thao tác chính với tcpdump: bắt và lưu gói tin, lọc theo host/port/giao thức, lọc nâng cao theo độ dài, byte header, cờ TCP, và hiển thị nội dung theo nhiều định dạng. Để học sâu hơn, đọc `man tcpdump` và `man pcap-filter`.

### Cheat Sheet tổng hợp

```bash
# ===== Capture & File =====
sudo tcpdump -i eth0                 # bắt trên eth0
sudo tcpdump -i any -c 100 -nn       # 100 gói, mọi interface, không resolve
sudo tcpdump -i eth0 -w out.pcap     # lưu ra file
tcpdump -r out.pcap                  # đọc file

# ===== Filter cơ bản =====
tcpdump host 10.10.10.10
tcpdump src host 10.10.10.10
tcpdump dst port 443
tcpdump icmp
tcpdump 'tcp and not port 22'        # bỏ qua SSH của chính mình
tcpdump 'host 10.0.0.5 and (port 80 or port 443)'

# ===== Filter nâng cao =====
tcpdump greater 1000
tcpdump less 64
tcpdump 'tcp[tcpflags] == tcp-syn'           # chỉ SYN
tcpdump 'tcp[tcpflags] & tcp-rst != 0'       # có RST
tcpdump 'ether[0] & 1 != 0'                  # multicast MAC

# ===== Hiển thị =====
tcpdump -q    # ngắn gọn
tcpdump -e    # kèm MAC
tcpdump -A    # ASCII
tcpdump -xx   # hex
tcpdump -X    # hex + ASCII

# ===== Đếm nhanh =====
tcpdump -r file.pcap <filter> -n | wc -l
```

### Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :--- | :--- | :--- |
| 2 | Option hiển thị địa chỉ dạng số | `-n` |
| 3 | Số gói ICMP trong `traffic.pcap` | `26` |
| 3 | IP hỏi MAC của `192.168.124.137` | `192.168.124.148` |
| 3 | Hostname trong DNS query đầu tiên | `mirrors.rockylinux.org` |
| 4 | Số gói chỉ có cờ RST | `57` |
| 4 | IP gửi gói > 15000 byte | `185.117.80.53` |
| 5 | MAC của host gửi ARP request | `52:54:00:7c:d3:5b` |

---

**Liên quan:** [Wireshark — SOC Packet Analysis Cheat Sheet](./wireshark.md) · [Network Traffic Basics](./Network-Traffic-Basics.md)
