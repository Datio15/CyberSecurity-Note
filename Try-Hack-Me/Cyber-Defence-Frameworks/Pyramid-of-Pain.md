# Pyramid Of Pain — TryHackMe Write-up

> **Room:** [Pyramid Of Pain](https://tryhackme.com/room/pyramidofpainax) · **Module:** Cyber Defence Frameworks · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu **Pyramid of Pain** (David Bianco, 2013) — mô hình xếp hạng các loại indicator theo mức độ **"đau"** mà attacker phải chịu khi defender phát hiện và chặn được chúng.

---

## Mục lục

- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Hash Values (Trivial)](#task-2--hash-values-trivial)
- [Task 3 — IP Address (Easy)](#task-3--ip-address-easy)
- [Task 4 — Domain Names (Simple)](#task-4--domain-names-simple)
- [Task 5 — Host Artifacts (Annoying)](#task-5--host-artifacts-annoying)
- [Task 6 — Network Artifacts (Annoying)](#task-6--network-artifacts-annoying)
- [Task 7 — Tools (Challenging)](#task-7--tools-challenging)
- [Task 8 — TTPs (Tough)](#task-8--ttps-tough)
- [Task 9 — Practical](#task-9--practical-the-pyramid-of-pain)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 1 — Introduction

| Tầng | Indicator | Mức "đau" cho attacker |
| :-: | :--- | :--- |
| 6 | **TTPs** | **Tough** — phải thay đổi cả cách tấn công |
| 5 | **Tools** | **Challenging** — phải viết hoặc mua công cụ mới |
| 4 | **Network/Host Artifacts** | **Annoying** — phải chỉnh cấu hình công cụ |
| 3 | **Domain Names** | **Simple** — đăng ký domain mới |
| 2 | **IP Addresses** | **Easy** — đổi IP |
| 1 | **Hash Values** | **Trivial** — chỉ cần sửa 1 byte |

**Ý chính:** Càng lên cao, indicator càng **khó phát hiện** nhưng attacker cũng càng **khó thay đổi**. Defender nên **hướng phát hiện lên các tầng trên**.

---

## Task 2 — Hash Values (Trivial)

- **Hash:** giá trị có độ dài cố định, dùng để định danh file.
  - **MD5** (128-bit): không an toàn, đã bị deprecate (RFC 6151).
  - **SHA-1** (160-bit): đã bị deprecate, dễ bị collision.
  - **SHA-2 / SHA-256** (256-bit): hiện vẫn an toàn.
- Tra cứu hash: **VirusTotal**, **MetaDefender Cloud**.
- **Vì sao là "Trivial":** đổi một bit trong file là hash thay đổi hoàn toàn → chặn theo hash rất dễ bị vượt qua.

**Q: Analyse the report associated with the hash `b8ef959a9176aef07fdca8705254a163b50b49a17217a4ff0107487f59d4a35d` here. What is the filename of the sample?**
> **Đáp án:** `Sales_Receipt 5606.xls`

---

## Task 3 — IP Address (Easy)

- Chặn IP trên firewall là việc **dễ nhất** với defender, nhưng attacker cũng đổi IP rất dễ.
- **Fast Flux:** kỹ thuật DNS của botnet, cho một domain trỏ tới **nhiều IP thay đổi liên tục** → chặn từng IP không có tác dụng.

**Q1: What is the first IP address the malicious process (PID 1632) attempts to communicate with?** *(xem phần network activity trong báo cáo Any.run)*
> **Đáp án:** `50.87.136.52`

**Q2: What is the first domain name the malicious process (PID 1632) attempts to communicate with?**
> **Đáp án:** `craftingalegacy.com`

---

## Task 4 — Domain Names (Simple)

- Khó đổi hơn IP một chút (phải mua domain, sửa DNS), nhưng nhiều nhà cung cấp DNS dễ dãi nên vẫn khá dễ.
- **Punycode attack:** dùng ký tự Unicode trông giống ký tự Latin để tạo domain giả. Vd: `adıdas.de` (chữ `ı` không có chấm) được mã hoá thành dạng `xn--...`.
- **URL shortener** (bit.ly, tinyurl...) che giấu đích thật. Thêm dấu **`+`** vào cuối link rút gọn để **xem trước** đích đến.
- Tab **Networking** trong Any.run hiển thị HTTP request, kết nối và **DNS request**.

**Q1: Go to this report on app.any.run and provide the first suspicious domain request you are seeing.**
> **Đáp án:** `craftingalegacy.com`

**Q2: What term refers to an address used to access websites?**
> **Đáp án:** `Domain Name`

**Q3: What type of attack uses Unicode characters in the domain name to imitate the a known domain?**
> **Đáp án:** `Punycode attack`

**Q4: Provide the redirected website for the shortened URL using a preview: https://tinyurl.com/bw7t8p4u**
> Truy cập `https://tinyurl.com/bw7t8p4u+`.
>
> **Đáp án:** `https://tryhackme.com/`

---

## Task 5 — Host Artifacts (Annoying)

Dấu vết attacker để lại **trên hệ thống**: giá trị registry, process đáng ngờ, file bị drop, mẫu thực thi... Nếu bị phát hiện ở tầng này, attacker phải **thay đổi công cụ/cách làm** → mất thời gian.

**Q1: A process named regidle.exe makes a POST request to an IP address based in the United States (US) on port 8080. What is the IP address?**
> **Đáp án:** `96.126.101.6`

**Q2: The actor drops a malicious executable (EXE). What is the name of this executable?**
> **Đáp án:** `G_jugk.exe`

**Q3: Look at this report by Virustotal. How many vendors determine this host to be malicious?**
> **Đáp án:** `9`

---

## Task 6 — Network Artifacts (Annoying)

Dấu hiệu trong **traffic mạng**: chuỗi **User-Agent**, thông tin C2, pattern URI trong POST request... Phát hiện bằng **Wireshark / TShark** (PCAP) hoặc log của IDS như **Snort**.

```bash
# Ví dụ: lọc các HTTP POST và xem URI / User-Agent bằng tshark
tshark -r analysis_file.pcap -Y http.request -T fields -e http.request.method -e http.host -e http.user_agent
```

- `Mozilla/4.0 (compatible; MSIE ...)`: chuỗi User-Agent kiểu cũ của **Internet Explorer**. Thời Netscape, các trang chỉ phục vụ nội dung đầy đủ cho "Mozilla", nên IE ghi "Mozilla/4.0 compatible" để được đối xử tương tự.

**Q1: What browser uses the User-Agent string shown in the screenshot above?**
> **Đáp án:** `Internet Explorer`

**Q2: How many POST requests are in the screenshot from the pcap file?**
> **Đáp án:** `6`

---

## Task 7 — Tools (Challenging)

- Attacker dùng: maldoc, backdoor C2, EXE/DLL tự viết, payload, password cracker...
- Phát hiện bằng: **AV signature**, detection rule, **YARA rule**.
- **Fuzzy hashing** (vd: **SSDeep**) cho phép đo **mức độ giống nhau** giữa các file. Hash mật mã như SHA-256 không làm được việc này, vì chỉ cần đổi một chút là hash khác hoàn toàn. Nhờ vậy có thể phát hiện các **biến thể** của cùng một tool.

**Q1: Provide the method used to determine similarity between the files.**
> **Đáp án:** `Fuzzy Hashing`

**Q2: Provide the alternative name for fuzzy hashes without the abbreviation.**
> **Đáp án:** `context triggered piecewise hashes` *(CTPH)*

---

## Task 8 — TTPs (Tough)

**TTPs (Tactics, Techniques & Procedures)** được mô tả trong **MITRE ATT&CK Matrix**, bao trùm toàn bộ chuỗi hành động từ phishing tới persistence và exfiltration. Phát hiện được TTP nghĩa là phát hiện **hành vi**, bất kể attacker dùng hash/IP/tool nào → attacker phải **thay đổi toàn bộ cách làm**.

**Q1: Navigate to ATT&CK Matrix webpage. How many techniques fall under the Exfiltration category?**
> **Đáp án:** `9`

**Q2: Chimera is a China-based hacking group that has been active since 2018. What is the name of the commercial, remote access tool they use for C2 beacons and data exfiltration?**
> Mở technique `T1041` (Exfiltration Over C2 Channel) → tìm Chimera → software `S0154`.
>
> **Đáp án:** `Cobalt Strike`

---

## Task 9 — Practical: The Pyramid of Pain

Bấm **View Site**, kéo thả mỗi mô tả vào đúng tầng của kim tự tháp:

| Mô tả | Tầng |
| :--- | :--- |
| The attacker has utilised these to accomplish their objective | **Tools** |
| The attackers plans and objectives | **TTPs** |
| These signatures can be used to attribute payloads and artefacts to an actor | **Hash Values** |
| An attacker has purchased this and used it in a typo-squatting campaign | **Domain Names** |
| These addresses can be used to identify the infrastructure an attacker is using for their campaign | **IP Addresses** |
| These artefacts can present themselves as C2 traffic for example | **Network Artifacts** |

**Q: Complete the static site. What is the flag?**
> **Đáp án:** `THM{PYRAMIDS_COMPLETE}`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Tên file của mẫu | `Sales_Receipt 5606.xls` |
| 3 | IP đầu tiên của PID 1632 | `50.87.136.52` |
| 3 | Domain đầu tiên của PID 1632 | `craftingalegacy.com` |
| 4 | Domain đáng ngờ đầu tiên | `craftingalegacy.com` |
| 4 | Địa chỉ để truy cập website | `Domain Name` |
| 4 | Tấn công dùng ký tự Unicode | `Punycode attack` |
| 4 | Trang đích của link rút gọn | `https://tryhackme.com/` |
| 5 | IP mà regidle.exe POST tới | `96.126.101.6` |
| 5 | File EXE bị drop | `G_jugk.exe` |
| 5 | Số vendor đánh dấu độc hại | `9` |
| 6 | Trình duyệt của User-Agent | `Internet Explorer` |
| 6 | Số POST request | `6` |
| 7 | Phương pháp đo độ giống nhau | `Fuzzy Hashing` |
| 7 | Tên đầy đủ của fuzzy hash | `context triggered piecewise hashes` |
| 8 | Số technique của Exfiltration | `9` |
| 8 | Tool C2 của Chimera | `Cobalt Strike` |
| 9 | Flag | `THM{PYRAMIDS_COMPLETE}` |
