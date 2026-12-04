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

## 3. Intruder（攻擊模式與操作設定）

Intruder 沒有直接叫做「Brute force」的選項，4 種模式本質上都是自動化替換 Payload，差別在於**字典數量與排列方式**：

| 攻擊模式 | 運作方式 | 適用情境 |
| --- | --- | --- |
| **Sniper** | 1 組字典，一次只替換 1 個標記位置 | 單一欄位爆破（最常用，建議先枚舉帳號再爆破密碼，總次數 `N + M`） |
| **Cluster bomb** | 多組字典進行全排列組合（笛卡兒積） | 同時爆破未知帳號與密碼（總次數 `N × M`） |
| **Pitchfork** | 多組字典平行對應（第 1 個配第 1 個） | 撞庫（已有配對好的帳密清單） |
| **Battering ram** | 1 組字典，同時填入所有標記位置 | 測試帳密相同，或多欄位須填同值（如新密碼 + 確認密碼） |

### 操作設定與判讀重點

- **Payload positions（位置標記）**：透過 `Add §`、`Clear §`、`Auto §` 在請求中設定替換範圍；攻擊時 `§` 標記與包夾的文字會被 Payload 取代。
- **Configuration vs. Processing**：
  - **Payload configuration（必填）**：定義原始資料來源（例如貼上帳密字典）。
  - **Payload processing（選填）**：送出前依序執行的加工規則（例如 MD5 雜湊、加前綴、Base64 編碼）。
- **執行與暫停恢復**：點擊 **Start attack** 啟動；若結果視窗左下角顯示 `Paused`，點右上角播放鍵（`▶`）或 `Attack → Resume` 繼續執行。
- **結果判讀**：點擊表格的 **Status code** 與 **Length** 排序，找出與多數錯誤回應不同的異常列（例如 `302` 重導向或回應長度明顯不同），即可鎖定有效 Payload。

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
