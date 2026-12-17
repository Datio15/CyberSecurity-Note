# Eviction — TryHackMe Write-up

> **Room:** [Eviction](https://tryhackme.com/room/eviction) · **Module:** Cyber Defence Frameworks · **Độ khó:** Easy
>
> **Mục tiêu:** Thực hành dùng **MITRE ATT&CK Navigator** để xác định TTP của nhóm **APT28**, dự đoán bước tiếp theo của attacker và tìm dấu vết của họ trong mạng.

---

## Kịch bản

**Sunny** là SOC analyst tại **E-corp**, công ty sản xuất **kim loại đất hiếm** cho khách hàng chính phủ và tư nhân. Cô nhận được báo cáo tình báo mật cho biết **APT28** có thể nhắm vào các tổ chức như E-corp. Nhiệm vụ: dùng **ATT&CK Navigator layer** mà room cung cấp (bấm *View Site*) để hiểu TTP của APT28, kiểm tra xem nhóm đã xâm nhập chưa, và ngăn chặn nếu có.

> **APT28** (Fancy Bear, Sofacy, `G0007`): nhóm tấn công được cho là liên quan tới cơ quan tình báo quân đội Nga (GRU).

**Cách làm:** đọc từng câu hỏi → xác định **tactic** (cột) → tìm technique được tô màu trong cột đó trên layer.

---

## Câu hỏi

**Q1: What is a technique used by the APT to both perform recon and gain initial access?**
> Cột **Reconnaissance** (Phishing for Information: `T1598.003`) và **Initial Access** (Phishing: `T1566.002`) đều có cùng một kỹ thuật.
>
> **Đáp án:** `Spearphishing link`

**Q2: Sunny identified that the APT might have moved forward from the recon phase. Which accounts might the APT compromise while developing resources?**
> Cột **Resource Development** → Compromise Accounts (`T1586.002`).
>
> **Đáp án:** `Email accounts`

**Q3: E-corp has found that the APT might have gained initial access using social engineering to make the user execute code for the threat actor. Sunny wants to identify if the APT was also successful in execution. What two techniques of user execution should Sunny look out for?** *(format: `<technique 1> and <technique 2>`)*
> Cột **Execution** → User Execution (`T1204.002`, `T1204.001`).
>
> **Đáp án:** `Malicious File and Malicious Link`

**Q4: If the above technique was successful, which scripting interpreters should Sunny search for to identify successful execution?** *(format: `<technique 1> and <technique 2>`)*
> Cột **Execution** → Command and Scripting Interpreter (`T1059.001`, `T1059.003`).
>
> **Đáp án:** `Powershell and Windows Command shell`

**Q5: While looking at the scripting interpreters identified in Q4, Sunny found some obfuscated scripts that changed the registry. Assuming these changes are for maintaining persistence, which registry keys should Sunny observe to track these changes?**
> Cột **Persistence** → Boot or Logon Autostart Execution (`T1547.001`).
>
> **Đáp án:** `Registry Run Keys`

**Q6: Sunny identified that the APT executes system binaries to evade defences. Which system binary's execution should Sunny scrutinize for proxy execution?**
> Cột **Defense Evasion** → System Binary Proxy Execution (`T1218.011`).
>
> **Đáp án:** `Rundll32`

**Q7: Sunny identified tcpdump on one of the compromised hosts. Assuming this was placed there by the threat actor, which technique might the APT be using here for discovery?**
> Cột **Discovery** (`T1040`). `tcpdump` dùng để bắt gói tin trên mạng.
>
> **Đáp án:** `Network Sniffing`

**Q8: It looks like the APT achieved lateral movement by exploiting remote services. Which remote services should Sunny observe to identify APT activity traces?**
> Cột **Lateral Movement** → Remote Services (`T1021.002`).
>
> **Đáp án:** `SMB/Windows Admin Shares`

**Q9: It looked like the primary goal of the APT was to steal intellectual property from E-corp's information repositories. Which information repository can be the likely target of the APT?**
> Cột **Collection** → Data from Information Repositories (`T1213.002`).
>
> **Đáp án:** `Sharepoint`

**Q10: Although the APT had collected the data, it could not connect to the C2 for data exfiltration. To thwart any attempts to do that, what types of proxy might the APT use?** *(format: `<technique 1> and <technique 2>`)*
> Cột **Command and Control** → Proxy (`T1090.002`, `T1090.003`).
>
> **Đáp án:** `External Proxy and Multi-hop Proxy`

---

## Tổng kết theo kill chain

| Tactic | Technique của APT28 | ID |
| :--- | :--- | :--- |
| Reconnaissance / Initial Access | Spearphishing Link | T1598.003 / T1566.002 |
| Resource Development | Compromise Email Accounts | T1586.002 |
| Execution | Malicious File, Malicious Link | T1204.002, T1204.001 |
| Execution | PowerShell, Windows Command Shell | T1059.001, T1059.003 |
| Persistence | Registry Run Keys / Startup Folder | T1547.001 |
| Defense Evasion | Rundll32 | T1218.011 |
| Discovery | Network Sniffing | T1040 |
| Lateral Movement | SMB/Windows Admin Shares | T1021.002 |
| Collection | Sharepoint | T1213.002 |
| Command and Control | External Proxy, Multi-hop Proxy | T1090.002, T1090.003 |

**Bài học:** Khi có threat intel về một nhóm APT, dùng ATT&CK Navigator để biết **nên tìm gì, ở đâu** (registry Run keys, `rundll32`, `tcpdump`, SMB admin share...) thay vì tìm kiếm mù quáng.

## Tổng hợp đáp án

| # | Đáp án |
| :-: | :--- |
| 1 | `Spearphishing link` |
| 2 | `Email accounts` |
| 3 | `Malicious File and Malicious Link` |
| 4 | `Powershell and Windows Command shell` |
| 5 | `Registry Run Keys` |
| 6 | `Rundll32` |
| 7 | `Network Sniffing` |
| 8 | `SMB/Windows Admin Shares` |
| 9 | `Sharepoint` |
| 10 | `External Proxy and Multi-hop Proxy` |
