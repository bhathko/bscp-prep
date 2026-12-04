# Burp Suite 基礎操作筆記

> 工具層面的操作集中在這裡；各類漏洞的原理與解題紀錄請看 [`../02-labs/README.md`](../02-labs/README.md)。

## 核心觀念

- 要讓 Burp 看到請求，**瀏覽器的流量必須經過 Burp**
- 想**修改請求再重新送出**，要用 **Repeater**

---

## 步驟 1：讓瀏覽器流量經過 Burp

直接用自己的 Chrome 或 Safari 開題目，Burp **看不到**請求。最簡單的做法是用 Burp 內建瀏覽器：

1. Burp 上方點 **Proxy** 分頁，再點 **Intercept**
2. 按 **Open browser**，會開啟 Burp 專用的 Chromium
3. 在**這個瀏覽器**裡打開題目網址

---

## 步驟 2：找到要改的請求

1. 在 Burp 瀏覽器裡正常操作題目，例如按登入或送出表單
2. 回到 Burp：**Proxy → HTTP history**
3. 在列表找到剛剛的請求（看 URL 和 Method，例如 `POST /login`）

> ⚠️ **網頁一直轉圈、載入不出來？**
> 通常是 **Intercept is on**，請求被 Burp 攔住了。
> 按 **Forward** 放行，或點一下改成 **Intercept off**。

### HTTP history 和 Target 用哪個找？

兩邊都能找到請求，也都能按右鍵 Send to Repeater。

| 地方 | 特色 |
| --- | --- |
| **Proxy → HTTP history** | 照時間排序，**找剛剛做的操作最快**（新手建議用這個） |
| **Target → Site map** | 照網站和路徑分成樹狀，適合看整個網站有哪些頁面 |

小技巧：在瀏覽器做一個動作，回 HTTP history 看最下面幾筆，就是剛剛送出的請求。

> ⚠️ **找不到圖片或靜態資源請求（例如 `GET /image?filename=...`）？**
> 點 HTTP history 上方的 **Filter** 列，確認沒有勾選隱藏 **Images**（或其他檔案類型）。如果雜訊太多，可在設定 Target Scope 後勾選 **Show only in-scope items**。

---

## 步驟 3：用 Repeater 修改並送出

1. 在 HTTP history 對請求**按右鍵 → Send to Repeater**（Mac 快捷鍵 `Cmd + R`）
2. 點上方的 **Repeater** 分頁
3. 左邊 **Request** 可以直接修改，例如參數、Cookie、Header、POST body
4. 按左上角橘色的 **Send** 按鈕
5. 右邊 **Response** 會顯示伺服器回傳的結果

可以反覆修改、按 Send，直到拿到想要的結果。

### ⚠️ 不要手動複製貼上請求

Repeater 除了請求內容，還要知道**送去哪台伺服器**，也就是右上角的 **Target**（網址、port、是否 HTTPS）。

- 用 **Send to Repeater**：Target 會自動帶好 ✅
- 手動複製貼上：Target 可能是空的或錯的，送不出去或送錯地方 ❌，要自己點右上角設定

### Repeater 常用注意事項

- **GET 第一行不能直接打空白，特殊字元要 URL Encode**：HTTP 第一行靠空白切分 `GET <路徑> HTTP/1.1`，在網址參數裡直接打空白（例如之後寫 SQLi 的 `OR 1=1`）會直接回 `400 Bad Request`。空白改用 `+` 或 `%20`（或反白按 `Cmd + U`）；`#` 編成 `%23`，真正的 `+` 編成 `%2b`
- **收到 `302 Found` 畫面看起來是空的**：Repeater 預設**不會自動跳轉**，按右上角的 **Follow redirection** 才能看到跳轉後的結果，同時留意 `Location` 與 `Set-Cookie` header
- **用右側 Inspector 快速編解碼**：在 Request 裡反白一段文字（URL 編碼、Base64、Cookie 等），右側 **Inspector** 會自動解碼顯示；直接在那裡改完按 **Apply changes**，Burp 會自動重新編碼寫回請求
- **改壞可以退回、分頁可以改名**：左上角 **`<` / `>`** 可以切換該分頁的請求歷史紀錄；**雙擊分頁標題**可改名（例如 `Lab1-image`），多步驟題目比較不會亂
- **Response 搜尋與瀏覽器預覽**：Response 太長時用最下方的搜尋欄找關鍵字（例如 `root:x:0:0`、`Congratulations`）；若 Render 畫不完整，對 Response 按右鍵 → **Show response in browser**，複製網址貼回 Burp 瀏覽器查看
- **POST 的空行不要刪**：修改 POST body 時，Burp 預設會自動更新 `Content-Length`（不用手算），但 **Header 與 Body 中間那一行空行**不能刪掉，否則請求格式會壞掉

---

## Repeater 的檢視方式：Pretty / Raw / Hex / Render

前幾種都是**同一個請求**，只是顯示方式不同。在任一個檢視裡修改，切到另一個也會看到。

| 檢視 | 顯示方式 | 什麼時候用 |
| --- | --- | --- |
| **Pretty** | 有顏色標示，JSON 這類格式會自動排版 | 閱讀內容，尤其是很長的 JSON |
| **Raw** | 原始 HTTP 文字，送出的就是畫面上這些 | **平常改請求都用這個** |
| **Hex** | 每個 byte 的 16 進位值 | 要改**打不出來的字元**或二進位資料 |
| **Render** | 把 HTML 畫成網頁（只有 Response 有） | 直接看回傳頁面長怎樣 |

### Hex 的格式

```text
0   47 45 54 20 2f 20 48 54 54 50 2f 31 2e 31 0d 0a   GET / HTTP/1.1..
```

- 最左邊：位置（offset）
- 中間：每個 byte 的 16 進位值，一列 16 個
- 右邊：對應的文字，打不出來的字元顯示成 `.`
- 例如 `0d 0a` 就是換行（CRLF），在 Raw 裡看不到

點一格就能改那個 byte，按右鍵可以插入或刪除 byte。

### 什麼時候需要 Hex

1. **二進位 / 檔案上傳裡的 Null byte**：在 URL 參數裡（如 `?filename=../../../etc/passwd%00.png`）直接在 Raw 打 `%00` 就有效，伺服器 URL decode 後會還原成 null byte（不要在 URL 列塞 raw `0x00`）；但若是在**不經 URL decode 的 body／檔案內容**裡送真正的 `0x00` byte，就要切 Hex 改
2. **檔案上傳繞過**：把檔案開頭改成圖片的 magic bytes，例如 PNG 的 `89 50 4E 47`
3. **檢查奇怪字元**：看有沒有隱藏的空白、換行或編碼問題

> 一般題目用 **Raw** 就夠了，遇到上傳或 null byte 題目再切 Hex。

---

## GET 和 POST

### 怎麼看是哪一個

看 Raw 的**第一行**開頭，或看 HTTP history 列表的 **Method** 欄位。

```http
GET /login?user=admin&pass=123 HTTP/1.1
```

```http
POST /login HTTP/1.1
```

### 兩者的差別

**GET**：參數放在網址 `?` 後面

```http
GET /search?q=hello&page=1 HTTP/1.1
Host: example.com

```

**POST**：參數放在最下面的 **body**，跟 header 之間**隔一行空行**

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 25

username=admin&password=1
```

POST 通常會多一行 `Content-Type`，說明 body 的格式。

### 是 GET 還是 POST，誰決定的？

通常**照著瀏覽器原本送的方式改就好**：

- 在網址列輸入網址或點連結：**GET**
- 送出表單：看網頁原始碼 `<form method="post">`，沒寫的話預設是 **GET**
- 登入、上傳檔案、修改資料這類操作，通常是 **POST**

### 想換 Method

在 Repeater 請求上**按右鍵 → Change request method**。Burp 會自動把 GET 轉成 POST，或把 POST 轉成 GET，參數也會跟著從網址搬到 body，或從 body 搬到網址。

> 有些題目只擋 GET 或只擋 POST，**換 Method 試試看**是常見解法。

---

## 在 Burp 裡看與改 Cookie

Burp 沒有像 Chrome DevTools 那樣的「Application → Cookies」分頁，Cookie 直接出現在 HTTP 標頭與右側 **Inspector** 中：

| 想看什麼 | 在 Burp 哪裡找 | 範例 |
| --- | --- | --- |
| **伺服器下發（設定）Cookie** | `POST /login`（常見 `302 Found`）的 **Response** 裡的 `Set-Cookie:` | `Set-Cookie: Admin=false; Secure; HttpOnly` |
| **瀏覽器送出 Cookie** | 登入**之後**的請求（如 `GET /my-account`）**Request** 裡的 `Cookie:` | `Cookie: session=xxx; Admin=false` |
| **像表格一樣快速改 Cookie** | Repeater / Intercept 右側 **Inspector → Request Cookies** | 改完按 **Apply changes** 自動寫回 Request |

> ⚠️ **在 Burp 看不到 Cookie 設定？常見原因：**
> 1. **看錯請求或方向**：`POST /login` 的 **Request** 還沒有新 Cookie，要看它的 **Response**（`Set-Cookie`），或點**下一筆**登入後的請求（如 `GET /my-account`）的 **Request**（`Cookie:`）。
> 2. **用一般 Chrome 開題目**：記得從 Burp 的 **Proxy → Intercept → Open browser** 開啟內建瀏覽器，流量才會進到 Burp。
> 3. **Repeater 改完只影響那一次請求**：想在瀏覽器操作時每次都帶改過的 Cookie，可在 Burp 內建瀏覽器的 DevTools 改、用 **Proxy → Intercept** 攔截修改，或設 **Proxy → Proxy settings → Match and replace**。

---

## 常用功能

| 功能 | 用途 |
| --- | --- |
| **Proxy → Intercept** | 請求送出**前**先攔下來，當場修改後按 Forward |
| **Proxy → HTTP history** | 查看所有經過 Burp 的請求 |
| **Repeater** | 手動修改請求、重複送出（最常用） |
| **Intruder** | 自動化暴力嘗試大量值（Community 版會限速） |
| **Decoder** | Base64、URL encode 等編碼轉換 |
| **Comparer** | 比對兩份請求或回應的差異（找 Blind 漏洞很好用） |
| **Collaborator** | （Pro）接收 OAST 外帶請求（SSRF / Blind XXE / Blind SQLi / XSS） |
| **Scanner** | （Pro）自動化弱點掃描與主動偵測 |

> 進階 Pro 功能與常用外掛請見 [`pro-features.md`](pro-features.md)。
> 💡 **工具會隨刷題慢慢累積**：初期只需熟練 **Proxy + HTTP history + Repeater**；遇到爆破再學 **Intruder**、比對盲注差異再學 **Comparer**、無回顯再學 **Collaborator**、前端 DOM 題再學 **DOM Invader**，不用一次全背。

---

## 常用快捷鍵（Mac）

| 快捷鍵 | 動作 |
| --- | --- |
| `Cmd + R` | Send to Repeater |
| `Cmd + I` | Send to Intruder |
| `Cmd + Shift + U` | URL-decode 選取文字 |
| `Cmd + U` | URL-encode 選取文字 |

---

## 解題流程速記

```text
開 Burp 內建瀏覽器 → 進題目 → 正常操作一次
→ Proxy / HTTP history 找請求（看是 GET 還是 POST）
→ 右鍵 Send to Repeater（不要手動複製）
→ Repeater 用 Raw 修改 → Send → 看 Response
→ 不行的話：換 Method、改編碼、切 Hex 試試
```

---

## Response 空白 / Communication error 排查（PortSwigger Lab）

**Communication error = 連不到伺服器**，跟 payload（例如 `../` 幾層）**無關**，請求根本沒送到。

- Response **整個空白** + Event log 紅字 `Communication error` → 連線問題
- Response **有內容**（`No such file` / 404）→ 連得到，是 payload／路徑問題

常見原因與解法：

1. **還沒真的送出或被攔住**：確認 Repeater 是否已按 **Send**，或 Proxy Intercept 開著忘記按 **Forward** 放行
2. **Repeater 分頁用到舊 lab 網址**（最常見）：PortSwigger 每次 Access the lab 會給新網址，舊的會失效。確認 Repeater 右上角 **Target 網址 == 瀏覽器網址列開頭那串**
3. **瀏覽器也打不開 lab**（`ERR_HTTP2_PROTOCOL_ERROR` / This site can't be reached）→ lab 過期，回 PortSwigger 按 **Access the lab** 拿新網址，重新抓請求
4. **Target 設定錯**：點右上角鉛筆，確認 **Port 443**、**Use HTTPS 打勾**
5. **HTTP/2 相容性異常**：在右側 **Inspector** 將協定從 **HTTP/2 切換為 HTTP/1** 再重送測試

> 最乾淨的做法：在目前能連的 lab 重新操作 → HTTP history 右鍵 Send to Repeater（開全新分頁，Target 保證正確），舊分頁關掉。

---

## 相關連結

- 漏洞筆記與解題紀錄：[`../02-labs/README.md`](../02-labs/README.md)
- Path Traversal（目錄遍歷）筆記：[`../02-labs/01-apprentice/01-server-side/01-path-traversal/README.md`](../02-labs/01-apprentice/01-server-side/01-path-traversal/README.md)
- Access Control（存取控制）筆記：[`../02-labs/01-apprentice/01-server-side/02-access-control/README.md`](../02-labs/01-apprentice/01-server-side/02-access-control/README.md)
- Authentication（身分驗證）筆記：[`../02-labs/01-apprentice/01-server-side/03-authentication/README.md`](../02-labs/01-apprentice/01-server-side/03-authentication/README.md)
- SSRF（伺服器端請求偽造）筆記：[`../02-labs/01-apprentice/01-server-side/04-ssrf/README.md`](../02-labs/01-apprentice/01-server-side/04-ssrf/README.md)
- File Upload（檔案上傳安全）筆記：[`../02-labs/01-apprentice/01-server-side/05-file-upload/README.md`](../02-labs/01-apprentice/01-server-side/05-file-upload/README.md)
