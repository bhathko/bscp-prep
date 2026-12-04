# PortSwigger Web Security Academy 解題紀錄（BSCP）

依 PortSwigger 官方 **Learning Path** 階段分層（`01-apprentice/` → `02-practitioner/`），各階段下再分成 **Server-side**、**Client-side**、**Advanced**，每個主題維持一個 `README.md`（集中放核心觀念、對照表與該階段所有關卡紀錄）。

- Burp Suite 基礎操作：[`../01-burp-suite/basics.md`](../01-burp-suite/basics.md)
- BSCP 進階功能：[`../01-burp-suite/pro-features.md`](../01-burp-suite/pro-features.md)

---

## Stage 1：Apprentice Learning Path (`01-apprentice/`)

### 01. Server-side vulnerabilities（進度：10 / 15）

| 順序 | 主題 | 關卡名稱（Learning Path） | 筆記資料夾 | 狀態 |
| --- | --- | --- | --- | --- |
| 1 | Path Traversal | File path traversal, simple case | [`01-path-traversal/`](01-apprentice/01-server-side/01-path-traversal/README.md) | ✅ 過關 |
| 2 | Access Control | Unprotected admin functionality | [`02-access-control/`](01-apprentice/01-server-side/02-access-control/README.md) | ✅ 過關 |
| 3 | Access Control | Unprotected admin functionality with unpredictable URL | [`02-access-control/`](01-apprentice/01-server-side/02-access-control/README.md) | ✅ 過關 |
| 4 | Access Control | User role controlled by request parameter | [`02-access-control/`](01-apprentice/01-server-side/02-access-control/README.md) | ✅ 過關 |
| 5 | Access Control | User ID controlled by request parameter, with unpredictable user IDs | [`02-access-control/`](01-apprentice/01-server-side/02-access-control/README.md) | ✅ 過關 |
| 6 | Access Control | User ID controlled by request parameter with password disclosure | [`02-access-control/`](01-apprentice/01-server-side/02-access-control/README.md) | ✅ 過關 |
| 7 | Authentication | Username enumeration via different responses | [`03-authentication/`](01-apprentice/01-server-side/03-authentication/README.md) | ✅ 過關 |
| 8 | Authentication | 2FA simple bypass | [`03-authentication/`](01-apprentice/01-server-side/03-authentication/README.md) | ✅ 過關 |
| 9 | SSRF | Basic SSRF against the local server | [`04-ssrf/`](01-apprentice/01-server-side/04-ssrf/README.md) | ✅ 過關 |
| 10 | SSRF | Basic SSRF against another back-end system | [`04-ssrf/`](01-apprentice/01-server-side/04-ssrf/README.md) | ✅ 過關 |
| 11 | File Upload | Remote code execution via web shell upload | [`05-file-upload/`](01-apprentice/01-server-side/05-file-upload/README.md) | ⏳ 進行中 |
| 12 | File Upload | Web shell upload via Content-Type restriction bypass | [`05-file-upload/`](01-apprentice/01-server-side/05-file-upload/README.md) | ⬜ 未開始 |
| 13 | OS Command Injection | OS command injection, simple case | `06-os-command-injection/` | ⬜ 未開始 |
| 14 | SQL Injection | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | `07-sql-injection/` | ⬜ 未開始 |
| 15 | SQL Injection | SQL injection vulnerability allowing login bypass | `07-sql-injection/` | ⬜ 未開始 |

### 02. Client-side vulnerabilities (`01-apprentice/02-client-side/`)

- 狀態：⬜ 未開始（進入 Client-side Learning Path 後依官方順序建立編號資料夾與清單）

### 03. Advanced vulnerabilities (`01-apprentice/03-advanced/`)

- 狀態：⬜ 未開始（進入 Advanced Learning Path 後依官方順序建立編號資料夾與清單）

---

## Stage 2：Practitioner Learning Path (`02-practitioner/`)

> 完成 Apprentice 基礎路線後，進階刷 BSCP 考試主戰場（Practitioner 難度）：

| 路線分類 | 資料夾 | 狀態 |
| --- | --- | --- |
| Server-side vulnerabilities | `02-practitioner/01-server-side/` | ⬜ 未開始 |
| Client-side vulnerabilities | `02-practitioner/02-client-side/` | ⬜ 未開始 |
| Advanced vulnerabilities | `02-practitioner/03-advanced/` | ⬜ 未開始 |

> **新增主題步驟**：在對應階段與分類下建立 `<NN-topic-name>/README.md`（編號照 Learning Path 順序，全小寫 kebab-case），再更新上方進度表連結與狀態。

---

## 每關紀錄格式（範本）

打完一關就照這個格式記一筆：

```markdown
### Lab N — Lab 名稱

- **難度**：Apprentice / Practitioner / Expert
- **BSCP 階段關聯**：Stage 1 (Foothold) / Stage 2 (PrivEsc) / Stage 3 (File Read)
- **漏洞點**：例如 `GET /image?filename=`
- **防禦機制**：無 / 過濾 `../` / 要求副檔名 ...
- **使用工具**：Proxy / Repeater / Intruder / Collaborator / Extension
- **關鍵觀察 / Payload**：
  `...`
- **結果**：✅ 過關 / ⏳ 待驗證 / ❌ 還在試
- **卡點筆記**：踩到的坑、怎麼定位問題、下次如何更快辨識
```

---

## 通用提醒

- 練習只在自己的 lab 實例上做；對沒授權的網站使用就是攻擊。
- Lab 網址每次 **Access the lab** 會變，舊的會失效（連不上 = `Communication error`）。
- Repeater 右上角 **Target 網址**要跟瀏覽器網址列開頭一致，否則送不出去。
