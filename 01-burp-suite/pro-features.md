# Burp Suite Professional 進階功能與外掛（BSCP 必備）

> BSCP 考試使用 **Burp Suite Professional**，善用以下工具能大幅縮短 4 小時內的偵測與利用時間。

---

## 1. Active / Passive Scanner

- **用途**：快速掃描全站已知注入點（SQLi、XSS、SSTI、XXE、OS Command Injection 等）
- **使用時機**：考試一開始先把網站核心功能完整點過一輪，同時讓 Scanner 針對重點端點跑 Audit，**不要空等掃描結束，邊掃邊手動測**。
- **小技巧**：
  - 先設定好 **Target → Scope**（只掃目標網域，避免掃到無關站點或登出連結）
  - 把 `/logout` 加入 Scope exclusion，避免掃描器把自己踢登出

---

## 2. Burp Collaborator

- **用途**：偵測 Out-of-Band (OAST) 互動（DNS / HTTP / SMTP），用於：
  - Blind SSRF / Blind XXE / Blind OS Command Injection / Blind SQLi
  - Password Reset Poisoning（Host Header 攻擊）
  - Stored / Blind XSS 竊取 Cookie
- **操作**：`Collaborator → Copy to clipboard` → 貼進 Payload → `Poll now` 查看互動紀錄

---

## 3. Intruder（攻擊類型速查）

| 攻擊類型 | 標記數 | 適用情境 |
| --- | --- | --- |
| **Sniper** | 1 或多個（輪流打） | 單一參數爆破、模糊測試（Fuzzing） |
| **Battering ram** | 多個（同時填同值） | 多個欄位必須相同（如新密碼 + 確認密碼） |
| **Pitchfork** | 多個（一對一配對） | 帳號與對應已知密碼配對 |
| **Cluster bomb** | 多個（笛卡兒積組合） | 爆破「帳號 × 密碼」所有組合 |

---

## 4. Repeater 進階技巧（BSCP 常用）

- **Group Tabs**：依目標或階段將 Repeater 分頁分組（如 `App1-Stage1`、`App1-Stage2`）
- **Send group in parallel (single-packet attack)**：測 **Race Conditions** 必備
- **HTTP/1.1 vs HTTP/2 切換**：測 **HTTP Request Smuggling** 時在右方 Inspector 調整 Protocol，並注意是否關閉 `Update Content-Length`

---

## 5. BSCP 推薦 BApp Extensions（隨學習補充）

| Extension | 用途 | 常用於 |
| --- | --- | --- |
| **Param Miner** | 爆破隱藏的 Header / Query / Cookie 參數 | Web Cache Poisoning、Host Header |
| **JWT Editor** | 檢視、修改、重簽 JWT（`none`、金鑰混淆、JWK/JKU） | JWT Attacks |
| **HTTP Request Smuggler** | 自動探測 CL.TE / TE.CL / H2.CL 等走私漏洞 | HTTP Request Smuggling |
| **Turbo Intruder** | 高速發包、精準競爭條件測試 | Race Conditions、速率限制繞過 |
| **DOM Invader** | 內建瀏覽器中自動追蹤 DOM Sources → Sinks | DOM XSS、Prototype Pollution |
| **Hackvertor** | 在請求內即時做多重編碼 / 解碼 | WAF 繞過、編碼測試 |

<!-- 之後實際用到哪個外掛，就在下面補充操作截圖與踩坑筆記 -->
