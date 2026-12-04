# 個人速查筆記（Cheatsheet 範本）

> 每次完成一個 PortSwigger 主題後，把**最常忘記的概念、判斷特徵與排查重點**濃縮整理到這裡，方便考前快速複習。

---

## 1. HTTP 與編碼備忘

| 項目 | 備忘 | 對應筆記 |
| --- | --- | --- |
| GET vs POST 切換 | Repeater 右鍵 `Change request method` | [`../01-burp-suite/basics.md`](../01-burp-suite/basics.md) |
| Pretty / Raw / Hex | 一般用 Raw；特殊位元組或檔頭用 Hex | [`../01-burp-suite/basics.md`](../01-burp-suite/basics.md) |
| 連線錯誤 vs 邏輯錯誤 | Response 空白 = 連不到；有回應內容 = 連得到 | [`../01-burp-suite/basics.md`](../01-burp-suite/basics.md) |

---

## 2. 各主題重點索引（隨刷題累積）

| 主題 | 關鍵觀察特徵 | 筆記連結 |
| --- | --- | --- |
| Path Traversal | 檔案/圖片讀取參數、路徑過濾方式與編碼差異 | [`../02-labs/01-apprentice/01-server-side/01-path-traversal/README.md`](../02-labs/01-apprentice/01-server-side/01-path-traversal/README.md) |
| Access Control | 查 `/robots.txt`、HTML inline `<script>` 找隱藏後台；改 `Cookie` 角色旗標；測 `/my-account?id=` IDOR（找外洩 GUID 或看原始碼預填密碼） | [`../02-labs/01-apprentice/01-server-side/02-access-control/README.md`](../02-labs/01-apprentice/01-server-side/02-access-control/README.md) |
| Authentication | 登入錯誤訊息差異可先枚舉帳號（Sniper `N+M` 取代 Cluster bomb `N×M`）；多階段登入拿第一階段 Session 直測受保護路徑 | [`../02-labs/01-apprentice/01-server-side/03-authentication/README.md`](../02-labs/01-apprentice/01-server-side/03-authentication/README.md) |
| SSRF | 請求參數帶完整 URL（如 `stockApi=`）或外連 Header，測本機 `localhost`、內網掃描與 Collaborator | [`../02-labs/01-apprentice/01-server-side/04-ssrf/README.md`](../02-labs/01-apprentice/01-server-side/04-ssrf/README.md) |
| _（完成下個主題後新增）_ | | |

---

## 3. 無合法帳號時的隱藏路徑偵察方法（黑箱 Recon）

在完全沒有參考帳號的黑箱測試中，找出 `/my-account`、`admin` 等受保護端點的 4 個方向：

| 偵察方式 | 具體做法 | 觀察重點 |
| --- | --- | --- |
| **前端原始碼與 JS 檔案** | 在 DevTools 或 Burp Site map 搜尋 `redirect`、`account`、`dashboard`、`login2` 等關鍵字 | 從前端路由與跳轉邏輯還原隱藏路徑 |
| **未登入頁面的 HTML 連結** | 檢查導覽列、頁尾連結並點擊測試 | 觸發 `302` 導回登入頁時，記錄原本目標路徑或網址參數（如 `?redirect=/my-account`） |
| **目錄與路徑枚舉（Forced Browsing）** | 使用字典檔搭配 Burp Intruder、`ffuf` 或 `gobuster` 掃描常見路徑 | 篩選回傳 `302`、`401`、`403`（而非 `404`）的端點 |
| **公開設定檔** | 直接存取 `/robots.txt` 或 `/sitemap.xml` | 檢查 `Disallow` 清單或站點索引是否直接列出後台／會員路徑 |
