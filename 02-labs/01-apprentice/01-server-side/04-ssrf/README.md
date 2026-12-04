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

### 3. 黑箱實戰：沒給前三碼 IP 與 Port 時怎麼用 Intruder 找？

真實環境不會像 Lab 一樣直接給 `192.168.0.x:8080`，直接全 IP × 全 Port 掃不完，正確策略是**「先找線索縮小範圍 → 分層用 Sniper 掃（`N + M`）」**：

1. **先從既有線索抓網段與 Port（不盲掃）**：
   - 觀察原本跳板請求的 URL（例如原始 `stockApi` 已經帶了 `:8080` 或內部網域）。
   - 雲端環境先打固定 Metadata IP：`http://169.254.169.254/`（免猜，常可直接拿到本機私有 IP 與子網）。
   - 若同時有讀檔漏洞（LFI / `file://`），直接讀 `/etc/hosts`、`/proc/net/route`、`/proc/net/fib_trie`、`/etc/resolv.conf` 確認內網網段。
   - 先用 **Intruder（Sniper）** 掃常見內部主機名稱（`localhost`、`admin`、`internal`、`api`、`backend`、`redis`、`jenkins`），往往比掃 IP 更快。
2. **依高機率私有網段分層掃存活主機（Host Discovery）**：
   - 常見起點：`127.0.0.1`（先掃本機 Port）→ `192.168.0.x` / `192.168.1.x` → `10.0.0.x`（可先掃各子網 `.1` 找活躍網段）→ `172.17.0.1-20`（Docker 容器預設網段）。
   - **Intruder 技巧**：掃最後一段 IP 時，Payload type 直接選 **`Numbers`**（`From: 1`、`To: 255`、`Step: 1`），不用手動貼字典。
3. **固定存活 IP 後再掃 Top Ports（Port Scanning）**：
   - 鎖定存活主機後，再換標記位置掃常見 Port 清單（`80, 443, 8080, 8443, 8000, 3000, 5000, 9000, 6379, 9200` 等），避免 1~65535 全掃。
4. **怎麼判斷某個 IP / Port 是活的？**（不只看 `200 OK`）：
   - **狀態碼與錯誤訊息差異**：`Connection refused`（主機活著但該 Port 沒開）vs. `Timeout`（主機不存在或被防火牆擋）。
   - **回應時間（Response received）**：主機活著但 Port 沒開通常毫秒級立刻拒絕；不存在的 IP 常卡好幾秒才超時，可在 Intruder 結果表比較耗時找出活著的主機。

---

## 常見防禦與繞過技巧對照

| 防禦方式 / 情境 | 觀察線索 | 繞過思路 / 手法 |
| --- | --- | --- |
| 無過濾（Basic SSRF against localhost） | API 參數帶有後端轉打網址（如 `stockApi=http://...`） | 直接改為 `http://localhost/admin`，讀回傳 HTML 的 `href` 再轉打操作端點 |
| 內網探測（Basic SSRF against another back-end system） | 跳板 API 可連至內部網段（如 `192.168.0.x:8080`） | 使用 Intruder（Sniper + Numbers `1`–`255`）依 `Status code` / `Length` 找出存活內網主機與 `/admin` |
| _（隨刷題進度補充）_ | | |

---

## 解題紀錄

### Lab 1 — Basic SSRF against the local server

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：商品詳細頁（detail）中具備伺服器轉打功能的 API（如 `POST /product/stock` 的 `stockApi=` 參數）
- **防禦機制**：無過濾；僅信任來自本機（`localhost`）的請求即可免驗證進入管理後台
- **使用工具**：Proxy → HTTP history、Repeater
- **關鍵觀察 / Payload**：
  1. 先找出站內可作為「跳板」的轉打 API（點進商品詳細頁觸發庫存查詢請求）。
  2. 將轉打目標改成 `http://localhost/admin` 送出，成功取回管理員後台 HTML。
  3. 從回傳 HTML 的 `href` 看到刪除連結（`/admin/delete?username=carlos`），再將目標改為 `http://localhost/admin/delete?username=carlos` 送出完成刪除。
- **結果**：✅ 過關
- **卡點筆記**：
  - 核心心法就是「先找哪支 API 會幫你轉打網址（跳板）」，再利用伺服器本身當起點去打外部連不到的 `localhost` 介面，之後一樣從回傳 HTML 的 `href` 接力送下一步請求。

### Lab 2 — Basic SSRF against another back-end system

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：庫存查詢 API（`stockApi=`）可作為跳板存取內網網段
- **防禦機制**：無過濾；內部系統信任來自內網的請求
- **使用工具**：Proxy → HTTP history、Intruder（Sniper + Numbers）、Repeater
- **關鍵觀察 / Payload**：
  1. 以 Intruder（Sniper + Numbers `1`–`255`）掃描 `http://192.168.0.§1§:8080/admin`，從狀態碼差異找出內網管理後台 IP。
  2. 鎖定該內網位址後，在 Repeater 依回傳的刪除連結完成目標操作。
- **結果**：✅ 過關
- **卡點筆記**：
  - 延伸思考了黑箱環境沒有提供前三碼 IP 與 Port 時的分層掃描策略（見上方第 3 節）。

<!-- 過關後照 02-labs/README.md 範本格式往下加 -->
