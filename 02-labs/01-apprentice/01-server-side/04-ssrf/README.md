# SSRF（Server-Side Request Forgery，伺服器端請求偽造）

- **分類**：Apprentice / Server-side（`01-apprentice/01-server-side/04-ssrf/`）
- **常見 BSCP 階段**：Stage 2 / Stage 3（存取內網管理介面、探測內網主機與服務、透過 Blind SSRF / Collaborator 驗證外連）
- **工具筆記**：[`../../../../01-burp-suite/basics.md`](../../../../01-burp-suite/basics.md) ｜ [`../../../../01-burp-suite/pro-features.md`](../../../../01-burp-suite/pro-features.md)（Intruder 掃內網 / Collaborator 測 Blind SSRF）

---

SSRF 的核心在於**讓伺服器幫你發請求**。由於請求是從伺服器內部發起，常常可以繞過防火牆或存取限制，連到外部瀏覽器無法直接造訪的目標（例如本機 `localhost` 或內部網路系統）。

---

## 核心觀念與觀察特徵

### 1. 看到什麼特徵要聯想到 SSRF？

- **請求參數包含 URL / Host / API 端點**：例如查詢庫存（`stockApi=http://...`）、從網址匯入檔案、抓取預覽圖、Webhook 回呼等。
- **特定 HTTP Header**：如 `Referer`、`Host` 等後端分析／紀錄系統可能會主動回連的欄位（常見於 Blind SSRF）。

### 2. 基本測試思路

1. **測試本機存取（Localhost）**：把目標 URL 改成 `http://localhost/...` 或 `http://127.0.0.1/...`，確認伺服器是否信任來自本機的請求（例如開放給本機的管理後台）。
2. **探測內網主機與 Port**：若目標是內部網段（如 `192.168.0.x`），可用 **Intruder（Sniper）** 掃描 IP 或 Port，依 `Status code`、`Length` 或回應錯誤訊息找出存活服務。
3. **觀察過濾與繞過**：若直接輸入 `127.0.0.1` 或 `admin` 被擋，檢查是否為黑名單、白名單，或能否搭配站內 Open Redirect 繞過。
4. **無回顯時測 Blind SSRF**：把 URL 換成 **Burp Collaborator** 網址，透過 `Poll now` 確認後端是否真的有發起 DNS / HTTP 請求。

---

## 常見防禦與繞過技巧對照

| 防禦方式 / 情境 | 觀察線索 | 繞過思路 / 手法 |
| --- | --- | --- |
| _（隨刷題進度補充）_ | | |

---

## 解題紀錄

<!-- 過關後照 02-labs/README.md 範本格式往下加 -->
