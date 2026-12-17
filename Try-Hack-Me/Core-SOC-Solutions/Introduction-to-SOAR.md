# Introduction to SOAR — TryHackMe Write-up

> **Room:** [Introduction to SOAR](https://tryhackme.com/room/soar) · **Module:** Core SOC Solutions · **Độ khó:** Easy
>
> **Mục tiêu:** Hiểu những thách thức của SOC truyền thống, cách **SOAR** (Security Orchestration, Automation and Response) giải quyết chúng, cấu trúc của **playbook** và xây dựng một workflow threat intelligence.

---

## Mục lục

- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Traditional SOC and Challenges](#task-2--traditional-soc-and-challenges)
- [Task 3 — Overcoming SOC Challenges with SOAR](#task-3--overcoming-soc-challenges-with-soar)
- [Task 4 — Building SOAR Playbooks](#task-4--building-soar-playbooks)
- [Task 5 — Threat Intel Workflow Practical](#task-5--threat-intel-workflow-practical)
- [Tổng hợp đáp án](#tổng-hợp-đáp-án)

---

## Task 1 — Introduction

SOC dùng rất nhiều công cụ (SIEM, EDR, firewall, threat intel platform...) và phải phối hợp với IT, ban quản lý. Khi số lượng mối đe doạ tăng, SOC gặp các vấn đề: **alert fatigue, quy trình thủ công, công cụ rời rạc, giao tiếp kém**. SOAR ra đời để giải quyết những vấn đề này.

---

## Task 2 — Traditional SOC and Challenges

**SOC** là trung tâm giám sát và bảo vệ tài sản số, kết hợp **con người + quy trình + công nghệ**.

### Năng lực chính của SOC

| Năng lực | Ví dụ |
| :--- | :--- |
| **Monitoring & Detection** | SIEM phát hiện nhiều lần đăng nhập thất bại |
| **Recovery & Remediation** | Isolate endpoint, xoá malware, block IP, khoá tài khoản (EDR, firewall, IAM) |
| **Threat Intelligence** | Feed IP, domain, hash độc hại |
| **Communication** | Phối hợp với IT / quản lý, tạo ticket |

### Thách thức

| Thách thức | Mô tả |
| :--- | :--- |
| **Alert Fatigue** | Quá nhiều alert (phần lớn là false positive) làm analyst quá tải, dễ bỏ sót alert thật |
| **Disconnected Tools** | Công cụ không tích hợp với nhau → phải chuyển qua lại giữa log firewall và log endpoint |
| **Manual Processes** | Quy trình không được tài liệu hoá ("tribal knowledge") → điều tra chậm, không nhất quán |
| **Talent Shortage** | Khó tuyển người, quá tải dẫn tới burnout, phản hồi chậm |

**Q: How would you describe the experience of an overload of security events being triggered within a SOC?**
> **Đáp án:** `Alert Fatigue`

---

## Task 3 — Overcoming SOC Challenges with SOAR

SOAR **hợp nhất các công cụ** (SIEM, EDR, firewall, IAM, ticketing) vào **một giao diện**, kèm quản lý case.

| Thành phần | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| **Orchestration** | **Kết nối và tích hợp** nhiều công cụ thành workflow liền mạch, dựa trên **playbook** | Alert brute-force VPN → query log SIEM → check threat intel → xác minh login thành công → escalate nếu cần |
| **Automation** | Tự động chạy playbook **không cần analyst bấm từng bước** | Nhận alert → query SIEM → check reputation IP → khoá user nếu độc hại → mở ticket |
| **Response** | Thực hiện hành động phản hồi **ngay từ giao diện SOAR** | Block IP trên firewall, disable user trên IAM, mở ticket |

> ⚠️ **SOAR không thay thế con người.** Analyst vẫn cần cho các điều tra phức tạp, hiểu ngữ cảnh kinh doanh và **viết playbook**.

### Câu hỏi

**Q1: The act of connecting and integrating security tools and systems into seamless workflows is known as?**
> **Đáp án:** `orchestration`

**Q2: What do we call a predefined list of actions to handle an incident?**
> **Đáp án:** `Playbook`

---

## Task 4 — Building SOAR Playbooks

**Playbook** = workflow định sẵn hướng dẫn điều tra và xử lý một loại alert.

### Playbook 1 — Phishing

```text
Alert "Suspicious email detected"
        │
        ▼
   Tạo ticket
        │
        ▼
  Có URL / attachment?
   ├─ Không có  → thông báo cho user
   ├─ URL       → check reputation (Threat Intel), phân tích redirect → độc hại? → block
   └─ Attachment→ phân tích bằng sandbox / AV → độc hại? → block
        │
        ▼
 Remediation: quarantine email, block sender, thông báo user bị ảnh hưởng
```

### Playbook 2 — CVE Patching

```text
1. SOAR lấy CVE mới từ advisory lists
2. Đánh giá ngưỡng rủi ro (mức nghiêm trọng, khả năng khai thác)
3. Tìm trong asset inventory các hệ thống bị ảnh hưởng
4. Tạo ticket vá lỗi
5. Test patch trên môi trường staging
6. Đẩy patch lên production nếu đạt
   → Nếu vẫn còn lỗ hổng sau khi vá: SOC xây dựng mitigation plan
```

**Kết luận:** SOAR tự động hoá việc lặp lại, còn **analyst đưa ra quyết định** (hành vi login có đáng ngờ không, patch đã triển khai đúng chưa...).

### Câu hỏi

**Q1: Is manual analysis vital within a SOAR workflow? Yay or Nay?**
> **Đáp án:** `Yay`

**Q2: From where is the CVE Patching playbook fetching the new CVEs?**
> **Đáp án:** `Advisory lists`

**Q3: In the CVE Patching playbook, if the assets are found vulnerable even after the patch is deployed, what does the SOC develop next?**
> **Đáp án:** `mitigation plan`

---

## Task 5 — Threat Intel Workflow Practical

**Kịch bản:** SOC từng mất rất lâu để điều tra một vụ breach vì thiếu tự động hoá. Nhiệm vụ: xây dựng workflow **tích hợp Threat Intelligence** bằng cách bật/tắt **Automate** hoặc **Manual** cho từng bước, sao cho flowchart chạy trơn tru.

Nguyên tắc: **tự động hoá các việc lặp lại**, **giữ thủ công các quyết định quan trọng hoặc không thể hoàn tác**.

| Bước | Tự động (Automate) | Thủ công (Manual) |
| :--- | :--- | :--- |
| **Case Ticket** | Tạo, giao, thông báo, cập nhật case | Xoá case |
| **Threat Intel** | Lấy dữ liệu TI, đặt lịch lấy, xử lý khi lấy lỗi | Xoá alert |
| **Data Extraction** | Trích xuất domain, IP, URL | Xử lý mối đe doạ mới / chưa biết |
| **Reputation Checks** | Xuất kết quả VirusTotal | Chạy test, xác nhận kết quả |
| **Course of Action** | Block domain/IP/URL, cập nhật ticket | **Analyst phê duyệt** |

**Q: What is the flag received?**
> **Đáp án:** `THM{AUT0M@T1N6_S3CUR1T¥}`

---

## Tổng hợp đáp án

| Task | Câu hỏi | Đáp án |
| :-: | :--- | :--- |
| 2 | Hiện tượng quá tải alert | `Alert Fatigue` |
| 3 | Kết nối, tích hợp công cụ thành workflow | `orchestration` |
| 3 | Danh sách hành động định sẵn | `Playbook` |
| 4 | Phân tích thủ công có quan trọng? | `Yay` |
| 4 | Nguồn CVE mới | `Advisory lists` |
| 4 | Bước tiếp theo nếu vẫn còn lỗ hổng | `mitigation plan` |
| 5 | Flag | `THM{AUT0M@T1N6_S3CUR1T¥}` |
