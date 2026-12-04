# PortSwigger Web Security Academy 解題紀錄（BSCP）

依 PortSwigger 官方分類分成 **Server-side**、**Client-side**、**Advanced** 三大類，每個主題一個資料夾（方便日後放截圖或筆記）。

- Burp Suite 基礎操作：[`../01-burp-suite/basics.md`](../01-burp-suite/basics.md)
- BSCP 進階功能：[`../01-burp-suite/pro-features.md`](../01-burp-suite/pro-features.md)

---

## 主題進度清單

### 01. Server-side Topics (`01-server-side/`)

| 主題 | 資料夾 | 常見 BSCP 階段 | 進度 |
| --- | --- | --- | --- |
| Path Traversal（目錄遍歷） | [`01-server-side/path-traversal/`](01-server-side/path-traversal/README.md) | Stage 3（讀檔） | 進行中 |
| SQL Injection | `01-server-side/sql-injection/` | Stage 1 / 2 / 3 | 未開始 |
| Authentication | `01-server-side/authentication/` | Stage 1 / 2 | 未開始 |
| OS Command Injection | `01-server-side/os-command-injection/` | Stage 3 | 未開始 |
| Business Logic Vulnerabilities | `01-server-side/business-logic/` | Stage 1 / 2 | 未開始 |
| Information Disclosure | `01-server-side/information-disclosure/` | Stage 1 / 2 | 未開始 |
| Access Control | [`01-server-side/access-control/`](01-server-side/access-control/README.md) | Stage 2 | 進行中 |
| File Upload Vulnerabilities | `01-server-side/file-upload/` | Stage 3 | 未開始 |
| Race Conditions | `01-server-side/race-conditions/` | Stage 1 / 2 | 未開始 |
| SSRF | `01-server-side/ssrf/` | Stage 2 / 3 | 未開始 |
| XXE Injection | `01-server-side/xxe/` | Stage 3 | 未開始 |
| NoSQL Injection | `01-server-side/nosql-injection/` | Stage 1 / 2 | 未開始 |
| API Testing | `01-server-side/api-testing/` | Stage 1 / 2 | 未開始 |
| GraphQL API Vulnerabilities | `01-server-side/graphql/` | Stage 1 / 2 | 未開始 |
| Web Cache Deception | `01-server-side/web-cache-deception/` | Stage 1 / 2 | 未開始 |
| Web LLM Attacks | `01-server-side/web-llm-attacks/` | Stage 2 / 3 | 未開始 |

### 02. Client-side Topics (`02-client-side/`)

| 主題 | 資料夾 | 常見 BSCP 階段 | 進度 |
| --- | --- | --- | --- |
| Cross-site Scripting (XSS) | `02-client-side/xss/` | Stage 1 / 2 | 未開始 |
| Cross-site Request Forgery (CSRF) | `02-client-side/csrf/` | Stage 1 / 2 | 未開始 |
| CORS | `02-client-side/cors/` | Stage 1 / 2 | 未開始 |
| Clickjacking | `02-client-side/clickjacking/` | Stage 1 / 2 | 未開始 |
| DOM-based Vulnerabilities | `02-client-side/dom-based/` | Stage 1 / 2 | 未開始 |
| WebSockets | `02-client-side/websockets/` | Stage 1 / 2 | 未開始 |

### 03. Advanced Topics (`03-advanced/`)

| 主題 | 資料夾 | 常見 BSCP 階段 | 進度 |
| --- | --- | --- | --- |
| Insecure Deserialization | `03-advanced/insecure-deserialization/` | Stage 2 / 3 | 未開始 |
| Server-side Template Injection (SSTI) | `03-advanced/ssti/` | Stage 3 | 未開始 |
| Web Cache Poisoning | `03-advanced/web-cache-poisoning/` | Stage 1 / 2 | 未開始 |
| HTTP Host Header Attacks | `03-advanced/host-header-attacks/` | Stage 1 / 2 | 未開始 |
| HTTP Request Smuggling | `03-advanced/http-request-smuggling/` | Stage 1 / 2 | 未開始 |
| OAuth Authentication | `03-advanced/oauth/` | Stage 1 / 2 | 未開始 |
| JWT Attacks | `03-advanced/jwt/` | Stage 1 / 2 | 未開始 |
| Prototype Pollution | `03-advanced/prototype-pollution/` | Stage 1 / 2 / 3 | 未開始 |
| Essential Skills | `03-advanced/essential-skills/` | 通用 | 未開始 |

> **新增主題步驟**：在對應分類下建立 `<topic-name>/README.md`（全小寫 kebab-case），再把上面表格的資料夾改成連結並更新進度。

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
