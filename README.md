# BSCP 認證學習與實戰筆記

> **Burp Suite Certified Practitioner (BSCP)** 備考知識庫：整合 Burp Suite 操作、PortSwigger Web Security Academy 解題紀錄、實戰方法論與模擬考檢討。

---

## 目錄結構

```text
bscp-prep/                             # BSCP 認證備考知識庫根目錄
├── README.md                          # 本頁：BSCP 總覽與備考進度
├── 01-burp-suite/                     # Burp Suite 工具操作筆記
│   ├── basics.md                      # 基礎操作（Proxy / Repeater / Raw-Hex / GET-POST / 排查）
│   └── pro-features.md                # BSCP 必備進階工具（Collaborator / Intruder / Scanner / Extensions）
├── 02-labs/                           # PortSwigger Learning Path 解題紀錄
│   ├── README.md                      # Learning Path 總進度追蹤表與每關紀錄範本
│   ├── 01-apprentice/                 # Stage 1：Apprentice Learning Path
│   │   ├── 01-server-side/            # Server-side vulnerabilities (10/15)
│   │   │   ├── 01-path-traversal/
│   │   │   ├── 02-access-control/
│   │   │   ├── 03-authentication/
│   │   │   ├── 04-ssrf/
│   │   │   └── 05-file-upload/
│   │   ├── 02-client-side/            # Client-side vulnerabilities
│   │   └── 03-advanced/               # Advanced vulnerabilities
│   └── 02-practitioner/               # Stage 2：Practitioner Learning Path
│       ├── 01-server-side/
│       ├── 02-client-side/
│       └── 03-advanced/
├── 03-methodology/                    # BSCP 實戰方法論與速查表
│   ├── study-checklist.md             # 考試三階段觀察與檢查清單
│   └── notes-cheatsheet.md            # 個人重點速查筆記（隨解題累積）
└── 04-practice-exams/                 # Mystery Labs 與 4 小時模擬考檢討
    └── README.md
```

---

## BSCP 考試架構速覽

- **時間**：4 小時實作考試（須使用 Burp Suite Professional）
- **題型**：2 個目標 Web 應用程式，每個目標包含 **3 個階段**（共 6 關）：
  1. **Stage 1 — Foothold（取得初始存取權）**：登入或接管一般使用者帳號
  2. **Stage 2 — Privilege Escalation（權限提升）**：提權至 `administrator`
  3. **Stage 3 — Server Compromise（讀取機密檔案）**：透過伺服器端漏洞讀取 `/home/carlos/secret`

---

## 備考進度總覽

| 階段 | 內容 | 入口 | 狀態 |
| --- | --- | --- | --- |
| 1. 工具熟練 | Burp Suite 基礎與 Pro 功能 | [`01-burp-suite/basics.md`](01-burp-suite/basics.md) / [`pro-features.md`](01-burp-suite/pro-features.md) | 進行中 |
| 2. 系統刷題 | Web Security Academy（Apprentice → Practitioner） | [`02-labs/README.md`](02-labs/README.md) | Apprentice Server-side 10/15（目前：File Upload） |
| 3. 方法論沉澱 | 階段檢核表與個人速查筆記 | [`03-methodology/study-checklist.md`](03-methodology/study-checklist.md) / [`notes-cheatsheet.md`](03-methodology/notes-cheatsheet.md) | 建立中 |
| 4. 實戰模擬 | Mystery Labs 與 Practice Exam（4hr 計時） | [`04-practice-exams/README.md`](04-practice-exams/README.md) | 未開始 |

---

## 安全與合規提醒

- 所有練習與 Payload 測試**僅限於自己開啟的 PortSwigger Lab 或合法授權環境**；對未授權網站進行測試屬於非法攻擊。
