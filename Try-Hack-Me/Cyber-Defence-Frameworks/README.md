# Cyber Defence Frameworks — TryHackMe (SOC Level 1)

> Module giới thiệu các framework phòng thủ như **Pyramid of Pain**, **Cyber Kill Chain**, **Unified Kill Chain** và **MITRE**. Các framework này giúp hiểu hành vi của attacker và cải thiện việc phát hiện, triage và phản hồi.

| # | Room | Loại | Nội dung chính | Write-up |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Pyramid Of Pain | Walkthrough | 6 tầng indicator, xếp theo mức "đau" khi attacker phải thay đổi | [Pyramid-of-Pain.md](./Pyramid-of-Pain.md) |
| 2 | Cyber Kill Chain | Walkthrough | 7 giai đoạn tấn công của Lockheed Martin | [Cyber-Kill-Chain.md](./Cyber-Kill-Chain.md) |
| 3 | Unified Kill Chain | Walkthrough | 18 giai đoạn, chia thành 3 nhóm In / Through / Out | [Unified-Kill-Chain.md](./Unified-Kill-Chain.md) |
| 4 | MITRE | Walkthrough | ATT&CK, Navigator, CTI, CAR, D3FEND, ATLAS, AADAPT | [MITRE.md](./MITRE.md) |
| 5 | Summit | Challenge | Đẩy attacker leo dần lên đỉnh Pyramid of Pain bằng hash, firewall, DNS, Sigma rule | [Summit.md](./Summit.md) |
| 6 | Eviction | Walkthrough | Dùng ATT&CK Navigator để đoán TTP của APT28 và tìm dấu vết của nhóm này | [Eviction.md](./Eviction.md) |

## So sánh nhanh các framework

| Framework | Câu hỏi nó trả lời | Ứng dụng cho SOC |
| :--- | :--- | :--- |
| **Pyramid of Pain** | Chặn indicator nào thì **attacker khó vượt qua nhất**? | Ưu tiên detection theo hướng TTP thay vì chỉ dựa vào hash/IP |
| **Cyber Kill Chain** | Cuộc tấn công đang ở **giai đoạn nào**? | Cắt đứt chuỗi tấn công càng sớm càng tốt |
| **Unified Kill Chain** | Chuỗi tấn công **hiện đại, đầy đủ** gồm những bước nào? | Threat modelling, thiết kế phòng thủ theo chiều sâu |
| **MITRE ATT&CK** | Attacker dùng **chiến thuật/kỹ thuật cụ thể** nào? | Ngôn ngữ chung để map alert, detection rule và threat intel |

```text
                     /\
                    /  \        TTPs                 ← Tough
                   /----\       Tools                ← Challenging
                  /------\      Network/Host Artifacts ← Annoying
                 /--------\     Domain Names         ← Simple
                /----------\    IP Addresses         ← Easy
               /------------\   Hash Values          ← Trivial
```

> Ghi chú: Repo đã có file [../MITRE.md](../MITRE.md) (ghi chú tiếng Anh về các tài nguyên MITRE). File [MITRE.md](./MITRE.md) trong thư mục này là bản write-up chi tiết theo từng task, bằng tiếng Việt.
