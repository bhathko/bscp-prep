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
| Path Traversal | 檔案/圖片讀取參數、路徑過濾方式與編碼差異 | [`../02-labs/01-server-side/path-traversal/README.md`](../02-labs/01-server-side/path-traversal/README.md) |
| Access Control | 查 `/robots.txt`（`Disallow`）、HTML inline `<script>` 找隱藏後台；檢查 `Cookie`／請求參數是否直接控制角色旗標 | [`../02-labs/01-server-side/access-control/README.md`](../02-labs/01-server-side/access-control/README.md) |
| _（完成下個主題後新增）_ | | |
