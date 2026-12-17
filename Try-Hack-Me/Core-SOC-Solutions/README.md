# Core SOC Solutions — TryHackMe (SOC Level 1)

> Module giới thiệu các giải pháp bảo mật cốt lõi mà một SOC analyst dùng hằng ngày: **EDR**, **SIEM** (Splunk, Elastic) và **SOAR**.

| # | Room | Nội dung chính | Write-up |
| :-: | :--- | :--- | :--- |
| 1 | Introduction to EDR | EDR là gì, so sánh với AV, agent/console, telemetry, điều tra alert trên EDR | [Introduction-to-EDR.md](./Introduction-to-EDR.md) |
| 2 | Introduction to SIEM | Log host-centric / network-centric, tính năng SIEM, ingest log, correlation rule | [Introduction-to-SIEM.md](./Introduction-to-SIEM.md) |
| 3 | Splunk: The Basics | Forwarder / Indexer / Search Head, giao diện Splunk, upload dữ liệu, SPL cơ bản | [Splunk-The-Basics.md](./Splunk-The-Basics.md) |
| 4 | Elastic Stack: The Basics | Elasticsearch, Logstash, Kibana, Beats, tab Discover, KQL, visualization, dashboard | [Elastic-Stack-The-Basics.md](./Elastic-Stack-The-Basics.md) |
| 5 | Introduction to SOAR | Thách thức của SOC, orchestration / automation / response, playbook | [Introduction-to-SOAR.md](./Introduction-to-SOAR.md) |

## Bức tranh tổng thể

```text
 Endpoint ──(EDR agent)──► EDR console ─┐
 Firewall / IDS / Proxy / Web server ───┼──► SIEM (Splunk / Elastic) ──► Alert ──► SOAR (playbook) ──► Response
 Cloud / IAM / Email gateway ───────────┘        ▲                                     │
                                                 └──────────── Threat Intel ◄──────────┘
```

- **EDR**: nhìn sâu vào **từng endpoint** (process tree, registry, file, network của host) và phản hồi ngay trên host (isolate, kill process, quarantine).
- **SIEM**: **tập trung log** từ mọi nguồn, chuẩn hoá (normalize), tương quan (correlate) và sinh alert.
- **SOAR**: **kết nối các công cụ** và **tự động hoá** quy trình xử lý alert bằng playbook.

> Đáp án trong các file được đối chiếu với write-up công khai của cộng đồng. TryHackMe thỉnh thoảng cập nhật room, nên hãy kiểm tra lại trên lab của bạn.
