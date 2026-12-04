# Access Control（存取控制）

- **分類**：Apprentice / Server-side（`01-apprentice/01-server-side/02-access-control/`）
- **常見 BSCP 階段**：Stage 2（Privilege Escalation，提權至 `administrator` 或存取管理員功能）
- **工具筆記**：[`../../../../01-burp-suite/basics.md`](../../../../01-burp-suite/basics.md)

---

存取控制決定「誰可以存取哪些資源、執行哪些動作」。如果網站只靠「把路徑藏起來」（Security through obscurity）而不做後端權限驗證，一旦攻擊者發現隱藏端點，就能直接越權操作。

---

## 核心觀念與觀察特徵

### 1. 從 `/robots.txt` 找隱藏的管理員路徑

- **觀察線索**：拿到新目標做初步偵察（Recon）時，固定先看 `/robots.txt`。
- **原理**：
  - `robots.txt` 是給搜尋引擎爬蟲看的規則檔，開發者常為了避免後台被 Google 等搜尋引擎收錄，把管理頁面寫進 `Disallow:` 清單（例如 `Disallow: /administrator-panel`）。
  - 這個檔案是公開可讀的，等於直接把隱藏 URL 告訴攻擊者；若伺服器端未對該路徑做身分／角色檢查，直接造訪就能取得管理員功能。
- **測試手法**：
  1. 在瀏覽器或 Burp Repeater 送出 `GET /robots.txt`。
  2. 檢查所有 `Disallow:` 條目，特別留意 `admin`、`panel`、`manage`、內部 API 等敏感路徑。
  3. 直接存取該路徑，驗證未登入或一般使用者權限下是否可直接操作。

### 2. 從 HTML inline `<script>`（前端 JS）找出隱藏的管理員路徑

- **觀察線索**：`/robots.txt` 沒有線索，或管理後台 URL 是難以猜測的隨機路徑時，檢查網頁回應中的 `<script>` 區塊與前端 JS 檔。
- **原理**：
  - 為了在前端決定是否顯示或導向管理員頁面，開發者常把條件判斷（如 `isAdmin`）和實際跳轉網址直接寫進 HTML 的 inline `<script>`。
  - 前端程式碼對任何使用者都是公開可見的，即使後台 URL 帶隨機字串（Unpredictable URL），只要看回應原始碼就能還原正確路徑；若後端沒再做權限驗證，直接造訪就能進入後台。
- **測試手法**：
  1. 在瀏覽器 View Source 或 Burp **Proxy → HTTP history** 檢查頁面回應的 HTML inline `<script>`（以及載入的 `.js` 檔）。
  2. 搜尋 `admin`、`href`、`location`、`panel`、`isAdmin` 等關鍵字，找出導向或動態建立連結的邏輯。
  3. 取出實際的管理員 URL 直接存取，測試後端是否缺少權限檢查。

### 3. 透過 Cookie / 請求參數竄改使用者角色（Client-controllable Role）

- **觀察線索**：登入一般會員帳號後，檢查登入回應的 `Set-Cookie` 與後續請求的 `Cookie`（也包含隱藏欄位、Query / Body 參數），留意是否有明顯的角色或權限旗標（如 `Admin=false`、`role=user`）。
- **原理**：
  - 伺服器沒有在後端依 Session 對應查詢資料庫確認使用者角色，而是直接信任用戶端送來的 Cookie 值作為權限判斷依據。
  - Cookie 與 HTTP 參數都完全在用戶端掌控之中，只要修改成對應的管理員值（例如 `Admin=true`），就能直接越權取得管理員權限（屬於垂直越權 Vertical Privilege Escalation）。
- **測試手法**：
  1. 以一般帳號登入，在 Burp **Proxy → HTTP history** 檢視 `Set-Cookie` 與 `Cookie` 標頭。
  2. 將請求送到 **Repeater**（或透過 Proxy Intercept / 瀏覽器 DevTools 修改），把角色 Cookie 改成管理員值（如 `Admin=true`）。
  3. 重送請求，確認頁面是否顯示 Admin panel 或可直接操作管理員功能。

### 4. 水平越權 / IDOR（透過請求參數 `id` 存取他人帳號資料）

- **觀察線索**：登入後存取個人頁面時，URL 帶有使用者識別參數（例如 `/my-account?id=wiener` 或 `/my-account?id=<GUID>`）。
- **原理**：
  - 後端直接依請求參數中的 `id` 查詢並回傳對應使用者的個人資料，卻未驗證該 `id` 是否屬於目前登入的 Session 擁有者（水平越權 / IDOR）。
  - 即使改用難以猜測的 GUID/UUID，只要 GUID 在站內公開頁面（如文章作者連結）曝光，仍可直接替換參數讀取他人資料；若個人頁面的 HTML 原始碼還把密碼回填在輸入框中（如 `<input type="password" value="...">`），甚至會直接洩漏管理員密碼（演變成垂直越權）。
- **測試手法**：
  1. 觀察 `/my-account?id=...` 參數格式（一般帳號名稱或 GUID）。
  2. 若為不可預測的 GUID，在站內公開頁面（例如部落格文章作者連結）尋找目標使用者的 GUID。
  3. 將 `id` 換成目標帳號（如 `carlos` 或 `administrator`），檢查回應頁面與 HTML 原始碼是否有 API key、敏感資料或預填密碼。

---

## 常見弱點與檢測對照

| 弱點類型 | 觀察線索 | 原理 | 檢測手法 |
| --- | --- | --- | --- |
| Unprotected admin functionality（`robots.txt` 暴露） | `/robots.txt` 含有 `Disallow:` 敏感路徑 | 只隱藏路徑避免爬蟲收錄，後端沒檢查管理員權限 | 請求 `GET /robots.txt` 取出 `Disallow` 路徑後直接存取 |
| Unprotected admin functionality（前端 JS / inline `<script>` 洩漏） | HTML 回應的 `<script>` 含有管理員判斷與導向網址 | 路徑雖不可預測，但導向邏輯寫在公開的前端程式碼且後端未驗權 | 檢視原始碼或 Burp Response 搜尋 `admin` / `href`，取出網址直接存取 |
| User role controlled by cookie / parameter | 登入後 `Set-Cookie` 或參數出現 `Admin=false` 等權限旗標 | 伺服器直接信任用戶端可控的 Cookie／參數來驗證角色 | 修改 Cookie 值（如 `Admin=true`）重送請求測試是否直接提權 |
| IDOR — Unpredictable user ID (GUID) | `/my-account?id=<GUID>`，且站內文章／連結帶有其他人的 GUID | 未檢查 `id` 與當前 Session 是否一致，且 GUID 在公開頁面外洩 | 從站內公開連結找到目標 GUID 後，替換 `/my-account?id=` 存取他人資料 |
| IDOR — Password disclosure | `/my-account?id=administrator` 回應 HTML 含有密碼欄位 | 未檢查 `id` 權限，且表單直接把現有密碼值輸出在 HTML 中 | 將 `id` 改成 `administrator`，檢視 Response 原始碼取得密碼並登入後台 |

<!-- 隨學習進度繼續補充其他 Access Control 類型 -->

---

## 解題紀錄

### Lab 1 — Unprotected admin functionality

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：`/robots.txt` 暴露隱藏管理員路徑
- **防禦機制**：僅在 `robots.txt` 標記 `Disallow`，後端無權限檢查
- **使用工具**：瀏覽器 / Proxy → HTTP history
- **關鍵觀察 / Payload**：存取 `GET /robots.txt` 從 `Disallow:` 清單取得管理員 URL，直接造訪並刪除目標使用者。
- **結果**：✅ 過關
- **卡點筆記**：開題偵察優先看 `/robots.txt`。

### Lab 2 — Unprotected admin functionality with unpredictable URL

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：HTML inline `<script>` 洩漏隨機管理員路徑
- **防禦機制**：使用不可預測的管理員 URL，但導向邏輯寫在公開的前端 JS 且後端無權限檢查
- **使用工具**：瀏覽器 View Source / Proxy → HTTP history
- **關鍵觀察 / Payload**：檢視網頁回應中的 inline `<script>` 判斷與導向邏輯，找出隱藏的管理員 URL 後直接造訪。
- **結果**：✅ 過關
- **卡點筆記**：`/robots.txt` 沒線索時，直接看 HTML 原始碼的 `<script>` 區塊。

### Lab 3 — User role controlled by request parameter

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：`Cookie: Admin=false`（登入後下發，後端直接信任用戶端送回的 Cookie 值）
- **防禦機制**：無後端角色驗證，僅依 Cookie 的 `Admin` 旗標判斷權限
- **使用工具**：Proxy → HTTP history、Repeater
- **關鍵觀察 / Payload**：
  1. 在 Repeater 取得帶有 `Cookie` 的請求，將 `Admin=false` 改為 `Admin=true`。
  2. 送出 `GET /my-account`，從回應 HTML 發現管理員後台路徑 `/admin`。
  3. 同一分頁維持 `Admin=true`，將第一行改為 `GET /admin` 送出，從回應的 `<a>` 連結找到刪除端點 `/admin/delete?username=carlos`。
  4. 再改路徑送出 `GET /admin/delete?username=carlos` 完成刪除。
- **結果**：✅ 過關
- **卡點筆記**：
  - 一開始在 Burp 裡找不到像 Chrome DevTools Application 分頁的 Cookie 設定畫面，改從 HTTP history 檢查 `Set-Cookie`（Response）與 `Cookie`（Request）後順利定位。
  - 在 Repeater 裡可以直接**沿用同一個分頁**保留改好的 Cookie，只換第一行路徑逐步跟進（`/my-account` → `/admin` → `/admin/delete?username=carlos`），不需切回瀏覽器就能一路解完。

### Lab 4 — User ID controlled by request parameter, with unpredictable user IDs

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 1 / Stage 2（水平越權 / IDOR）
- **漏洞點**：`GET /my-account?id=<GUID>`
- **防禦機制**：使用不可預測的 GUID 作為使用者 ID，但後端未驗證存取權限且 GUID 曝光於站內公開頁面
- **使用工具**：瀏覽器 / Proxy → HTTP history / Repeater
- **關鍵觀察 / Payload**：從站內公開頁面（如文章作者連結）取得目標使用者的 GUID，替換 `/my-account?id=` 參數讀取目標資料。
- **結果**：✅ 過關
- **卡點筆記**：_（已依截圖同步過關狀態，如有個人心得或卡點可再補充）_

### Lab 5 — User ID controlled by request parameter with password disclosure

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 2 (PrivEsc)
- **漏洞點**：`GET /my-account?id=administrator`（回應 HTML 預填密碼欄位）
- **防禦機制**：後端未驗證 `id` 是否屬於目前使用者，且頁面直接輸出密碼值
- **使用工具**：Proxy → HTTP history / Repeater
- **關鍵觀察 / Payload**：將 `id` 改為 `administrator`，從回應原始碼取得管理員密碼後登入管理員帳號。
- **結果**：✅ 過關
- **卡點筆記**：_（已依截圖同步過關狀態，如有個人心得或卡點可再補充）_

<!-- 過關後照 02-labs/README.md 範本格式往下加 -->
