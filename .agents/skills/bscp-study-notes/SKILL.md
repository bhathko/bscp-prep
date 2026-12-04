---
name: bscp-study-notes
description: >-
  Use this skill when the user wants to record, organize, or review BSCP
  (Burp Suite Certified Practitioner) and PortSwigger Web Security Academy
  study notes in this workspace—including logging completed or in-progress labs,
  adding Burp Suite tool tips or troubleshooting notes, updating progress tables,
  summarizing cheatsheets, recording Mystery Labs or practice exams, or getting
  guided hints when stuck on a lab.
---

# BSCP 學習筆記自動分類與刷題陪跑

在 `bscp-prep` 知識庫中，協助使用者把口語化的刷題紀錄、工具踩坑、漏洞觀察與模擬考復盤，自動分類並維持一致的筆記結構與進度同步。

---

## 1. 自動分類規則（Routing）

依使用者提供的內容，自動歸類到對應檔案；若單次訊息同時包含多類資訊（例如「過了一關 + 學到一個 Burp 快捷鍵」），拆開寫進各自的檔案：

| 內容類型 | 目標位置 |
| --- | --- |
| Burp 基礎操作（Proxy / Repeater / Raw-Hex / Filter / 連線排查 / 常用快捷鍵） | `01-burp-suite/basics.md` |
| Burp Pro 進階功能與外掛（Scanner / Collaborator / Intruder 進階 / BApp Extensions） | `01-burp-suite/pro-features.md` |
| 單一漏洞主題的原理、繞過技巧、每關解題紀錄 | `02-labs/<stage>/<category>/<NN-topic-kebab-case>/README.md` |
| 跨主題的「看到什麼線索測什麼」、考前速查與三階段檢核 | `03-methodology/notes-cheatsheet.md`、`03-methodology/study-checklist.md` |
| Mystery Labs 與 4 小時 Practice Exam 計時復盤 | `04-practice-exams/README.md`（單次詳細復盤另存 `YYYY-MM-DD-practice-XX.md`） |

> 漏洞主題所屬階段（`01-apprentice` / `02-practitioner`）、分類（`01-server-side` / `02-client-side` / `03-advanced`）與編號資料夾名稱，以 `02-labs/README.md` 的 Learning Path 進度清單為準。

---

## 2. 寫入與同步步驟

1. **先讀取目標檔案**：編輯前先確認現有結構與語氣，避免重複記錄或破壞排版。
2. **建立新主題資料夾（如尚未建立）**：
   - 在對應階段與分類下建立 `02-labs/<stage>/<category>/<NN-topic>/README.md`（單一主題維持一個 `README.md`）。
   - 開頭包含：分類、常見 BSCP 階段、工具筆記連結（注意深度為 `../../../../01-burp-suite/`）、核心觀念／判斷特徵、繞過技巧對照表（如適用）、以及 `## 解題紀錄`。
3. **每關解題紀錄格式**（沿用 `02-labs/README.md` 範本）：
   ```markdown
   ### Lab N — Lab 名稱

   - **難度**：Apprentice / Practitioner / Expert
   - **BSCP 階段關聯**：Stage 1 (Foothold) / Stage 2 (PrivEsc) / Stage 3 (File Read)
   - **漏洞點**：例如 `GET /image?filename=`
   - **防禦機制**：無 / 過濾規則 / 驗證方式
   - **使用工具**：Proxy / Repeater / Intruder / Collaborator / Extension
   - **關鍵觀察 / Payload**：
     `...`
   - **結果**：✅ 過關 / ⏳ 待驗證 / ❌ 還在試
   - **卡點筆記**：踩到的坑、怎麼定位問題、下次看到什麼特徵能更快辨識
   ```
4. **同步更新關聯索引**：
   - 新增或推進主題時，同步更新 `02-labs/README.md` 的主題連結與進度欄（`未開始` → `進行中` → `已完成`）。
   - 當有新的高頻工具技巧、漏洞判斷特徵，或完成整個主題時，同步把濃縮重點補進 `03-methodology/notes-cheatsheet.md` 或 `03-methodology/study-checklist.md`。
   - 若整體備考主階段或目前主打主題有變動，順手更新根目錄 `README.md` 的進度總覽。
5. **輕量復盤引導**：
   - 記錄完畢後，回覆精簡摘要與修改檔案連結。
   - 若使用者這次記錄缺少「判斷線索」或「卡點」，可視情況順口補問 1 句簡短問題（例如「這題是看到什麼特徵才想到測這個的？」），協助強化 BSCP 無提示考場的條件反射；不要一次追問太多題。

---

## 3. 解題卡關陪跑原則

當使用者表示某關卡住、送出去沒反應或解不出來時：

1. **先排查環境與基礎操作**：優先確認是否為 Lab 過期（`Communication error`）、Repeater Target 設錯、HTTP history Filter 隱藏、GET URL 空白／特殊字元未編碼、或 302 未按 `Follow redirection`。
2. **分層提示（預設不直接爆雷）**：
   - 第一層：指出該觀察哪個請求、參數或回應細節。
   - 第二層：點出可能的防禦機制或核心原理。
   - 第三層：給具體 Payload 方向或完整解法（僅在使用者明確要求看解答，或前兩層後仍卡關時提供）。
3. **收尾沉澱**：問題解決後，主動詢問是否要把這次的卡點或過關紀錄寫進筆記。

---

## 4. 寫作風格與合規原則

- **語言與風格**：使用繁體中文，語氣平實好讀、多用表格與重點條列；強調「觀察線索 → 原理 → 手法」，不要只堆砌 Payload。
- **合規邊界**：所有測試方法與解題紀錄僅限於使用者自己開啟的 PortSwigger Web Security Academy Lab 或合法授權環境。
