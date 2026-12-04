# Authentication（身分驗證）

- **分類**：Apprentice / Server-side（`01-apprentice/01-server-side/03-authentication/`）
- **常見 BSCP 階段**：Stage 1 / Stage 2（Foothold / 帳號接管）
- **工具筆記**：[`../../../../01-burp-suite/basics.md`](../../../../01-burp-suite/basics.md) ｜ [`../../../../01-burp-suite/pro-features.md`](../../../../01-burp-suite/pro-features.md)（Intruder 爆破設定）

---

身分驗證漏洞常見於密碼機制、多因素驗證（2FA/MFA）、以及忘記密碼／帳號恢復流程。測試重點是**觀察每一個驗證步驟與 Session 狀態的關聯**，確認後端是否真的強制走完所有驗證關卡。

---

## 核心觀念與觀察特徵

### 1. 2FA 簡易繞過（2FA Simple Bypass）

- **觀察線索**：多步驟登入流程中（第一階段帳密 `/login` → 第二階段驗證碼 `/login2`），通過帳密後頁面停在輸入 2FA 驗證碼的畫面。
- **原理**：
  - 後端在第一階段（帳密驗證）通過後，就直接把該 Session 標記為「已完全登入」，沒有在 `/my-account` 等受保護頁面再次檢查使用者是否已完成第二階段（2FA）。
  - 因此只要直接跳過 `/login2`，手動前往受保護端點即可繞過 2FA。
- **為何先登入自己帳號（如 `wiener:peter`）**：
  - 屬於**偵察步驟**，目的是先走完一次完整合法流程，確認登入成功後的目標路徑（例如 `/my-account`）。
  - 若完全沒有合法帳號可參考，請參考 [`../../../../03-methodology/notes-cheatsheet.md`](../../../../03-methodology/notes-cheatsheet.md) 的「無合法帳號時的隱藏路徑偵察方法」。
- **測試手法**：
  1. 先用自己帳號完成正常登入流程，記下登入後的受保護路徑（如 `/my-account`）。
  2. 以目標帳號通過第一階段帳密登入，停在 `/login2` 時，直接將網址或 Repeater 請求路徑改為 `/my-account` 並送出。

### 2. Session 判斷原則（線索推理 vs. 實際驗證）

- **實戰懷疑線索**：走完正常 2FA 流程時，若觀察到「第一階段登入就發了 `session`、第二階段通過後 `session` 也沒換新、且得知跳轉目標是 `/my-account`」，這會是很好的**懷疑線索**，值得立刻測試第一階段 Session 是否已經具備登入權限。
- **避免誤判的驗證原則**：
  - **拿到 `Set-Cookie: session=...` 或 Session ID 未換新，本身不代表一定存在 2FA 繞過**：安全的網站也可能先發 pre-auth 狀態的 Session，或在同一組 Session ID 下僅於後端更新驗證狀態（檢查 Session ID 是否換發主要是測 **Session Fixation**）。
  - **最終定案靠實測**：直接拿**第一階段的 Session** 請求受保護頁面（`/my-account`），只要回傳 `200 OK` 並拿到目標資料，2FA 繞過漏洞即成立。

### 3. 透過錯誤訊息差異進行帳號枚舉（Username Enumeration via Different Responses）

- **觀察線索**：登入失敗時，網頁回傳的錯誤提示會區分「帳號錯誤」（如 `Invalid username`）與「密碼錯誤」（如 `Incorrect password`），或回應長度（`Length`）有細微差異。
- **原理**：
  - 帳號存在與否會產生不同回應，攻擊者就能把「未知帳號 × 未知密碼」的二維爆破拆成兩次單一欄位爆破。
  - 若帳號與密碼字典各 100 筆：直接用 **Cluster bomb** 需要 `100 × 100 = 10,000` 次；改用兩階段 **Sniper**（先枚舉帳號、固定有效帳號後再爆破密碼）只需 `100 + 100 = 200` 次，大幅縮短爆破時間。
- **測試手法**：
  1. 將 `POST /login` 送進 **Intruder**，模式選 **Sniper**。
  2. 第一階段：只標記 `username=§...§`，載入帳號 Simple list；依 **Length** 排序或搜尋錯誤訊息差異，找出回傳「密碼錯誤」（代表帳號存在）的有效帳號。
  3. 第二階段：固定該有效帳號，只標記 `password=§...§`，載入密碼 Simple list；依 **Status code**（如 `302`）與 **Length** 排序鎖定正確密碼。

---

## 常見弱點與檢測對照

| 弱點類型 | 觀察線索 | 原理 | 檢測手法 |
| --- | --- | --- | --- |
| 2FA simple bypass | 登入分成 `/login` 與 `/login2` 兩階段 | 第一階段通過就視為已登入，受保護端點沒檢查是否完成 2FA | 通過第一階段停在 `/login2` 時，帶著該 Session 直接請求 `/my-account` |
| Username enumeration via different responses | 登入錯誤訊息區分 `Invalid username` 與 `Incorrect password` | 回應差異洩漏有效帳號，讓爆破從 `N×M` 降為 `N+M` | 用 Intruder（Sniper）先枚舉帳號（看 Length / 錯誤訊息），固定帳號後再爆破密碼（看 `302`） |

<!-- 隨學習進度繼續補充其他 Authentication 類型 -->

---

## 解題紀錄

### Lab — Username enumeration via different responses

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 1 (Foothold)
- **漏洞點**：`POST /login`（`username` 與 `password` 欄位錯誤訊息不一致）
- **防禦機制**：無速率限制，且錯誤回應直接揭露「帳號不存在」或「密碼錯誤」
- **使用工具**：Proxy → HTTP history、Intruder（Sniper + Simple list）
- **關鍵觀察 / Payload**：
  1. 觀察登入回應會區分帳號錯（`Invalid username`）與密碼錯（`Incorrect password`）。
  2. 先用 Intruder（Sniper）跑帳號清單找出有效帳號，再固定該帳號跑密碼清單。
  3. 嘗試次數從 Cluster bomb 的 `100 × 100 = 10,000` 次降為兩段 Sniper 的 `100 + 100 = 200` 次（單段最多 100 次）。
- **結果**：✅ 過關
- **卡點筆記**：
  - 看到帳密字典各上百筆時，先觀察登入失敗的回應文字、長度或狀態碼有沒有差異，能先枚舉帳號就不要直接用 Cluster bomb 硬撞。

### Lab — 2FA simple bypass

- **難度**：Apprentice
- **BSCP 階段關聯**：Stage 1 (Foothold)
- **漏洞點**：`/login2`（2FA 驗證步驟）可被跳過，直接存取 `/my-account`
- **防禦機制**：僅在登入流程前端導向 `/login2`，後端未於受保護頁面驗證 2FA 完成狀態
- **使用工具**：Proxy → HTTP history / 瀏覽器（或 Repeater）
- **關鍵觀察 / Payload**：
  1. 先用自己的帳號（`wiener:peter`）走完完整 2FA 登入，觀察到第一階段就已發放 `session`、輸入 2FA 後 `session` 未更新，且成功後跳轉至 `/my-account`。
  2. 據此合理懷疑系統在第一階段就已發放「已登入狀態」的 Session，接著用目標帳號通過第一階段停在 `/login2` 時，直接改打 `GET /my-account`，成功拿到 `200 OK` 並進入目標會員頁。
- **結果**：✅ 過關
- **卡點筆記**：
  - 觀察「登入時發 session + 過 2FA 沒換 session + 得知跳轉路徑」是很好的測試起點，但實戰上仍要記得：不能只看有沒有換 Session ID 就下定論（安全網站也可能只改後端狀態），一定要實際拿第一階段 Session 打受保護頁面確認是否回 `200 OK`。

<!-- 之後的關卡照上面格式往下加 -->
