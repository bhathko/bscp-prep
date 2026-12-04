# BSCP 考試階段檢核表（學習整理範本）

> 本頁用於整理你自己在練習 PortSwigger Academy 時歸納出的觀察重點與檢查流程，依 BSCP 三階段架構分類。

---

## 前置準備（開考前 / 開題前）

- [ ] 確認 Burp Suite 內建瀏覽器運作正常
- [ ] 在 **Target → Scope** 設定目標網域，並排除 `/logout` 等會中斷連線的路徑
- [ ] 先手動完整操作一次網站所有功能（建立完整 Site map 與 HTTP history）
- [ ] 依目標與階段分組管理 Repeater 分頁

---

## Stage 1 — 初始存取階段（Foothold）觀察清單

- 登入、註冊、忘記密碼流程（比對錯誤訊息／回應長度差異做 Username Enumeration；多階段登入 / 2FA 拿第一階段 Session 直測 `/my-account`）
- Session / Cookie / Token 管理方式（區分 pre-auth Session、Session Fixation 與權限狀態）
- 無合法帳號時的隱藏路徑偵察：前端 JS 搜尋（`redirect`、`account`、`dashboard`、`login2`）、未登入頁觸發 `302` / `?redirect=`、Forced Browsing（篩 `302`/`401`/`403`）、`/robots.txt` 與 `/sitemap.xml`
- 前端互動功能（留言、搜尋、回饋表單等）
- _（隨刷題補充你自己的關鍵觀察）_

---

## Stage 2 — 權限管理階段（Privilege Escalation）觀察清單

- 檢查 `/robots.txt` 的 `Disallow:` 清單，找尋未受保護的隱藏管理員路徑
- 檢查 HTML inline `<script>` 與前端 `.js` 檔，留意管理員判斷邏輯或隱藏／不可預測的後台跳轉 URL
- 檢查登入後的 `Set-Cookie` / `Cookie` 與請求參數，測試是否直接用用戶端可控欄位（如 `Admin=false`）驗證角色權限
- 帳號角色切換、管理員功能端點
- HTTP 請求標頭、參數與 API 權限檢查
- 站內快取、代理與驗證機制
- 尋找具備「伺服器轉打網址（跳板）」功能的 API（如 `stockApi=`），測試 SSRF 存取 `http://localhost/admin` 或內網管理介面
- _（隨刷題補充你自己的關鍵觀察）_

---

## Stage 3 — 伺服器端驗證階段（Target Verification）觀察清單

- 檔案讀取、上傳、匯入/匯出功能
- 樣板渲染、序列化資料、外部請求功能
- 資料庫查詢與系統整合介面
- _（隨刷題補充你自己的關鍵觀察）_

---

## 卡關時的排查步驟

1. 確認是否為環境連線問題（參考 [`../01-burp-suite/basics.md`](../01-burp-suite/basics.md) 的 `Communication error` 排查）
2. 回到 **Target → Site map** 檢查有沒有漏看的端點、JS 檔案或隱藏參數
3. 確認請求的 Method、Content-Type、編碼格式與 Session 狀態是否正確
4. 記錄卡點並回到對應主題筆記複習
