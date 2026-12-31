# 🌊 AI 海洋垃圾辨識與污染監測系統

**AI Marine Waste Recognition and Pollution Monitoring System**

## 一、專案簡介

本專案結合人工智慧（AI）、影像辨識、網頁開發及關聯式資料庫技術，建立海洋垃圾辨識與污染通報管理平台。

使用者可透過網頁上傳海洋垃圾照片，由 AI 模型提供垃圾分類建議，經人工確認後，將辨識結果、發現地點及時間儲存至資料庫，並透過統計圖表呈現污染通報情況。

## 二、專案目標

- 建立海洋垃圾影像辨識功能。
- 建立會員登入及污染通報系統。
- 設計符合第三正規化的關聯式資料庫。
- 實現資料新增、查詢、修改及刪除（CRUD）。
- 提供污染通報統計與視覺化分析。
- 建立管理員後台及資料安全機制。

## 三、開發技術

| 技術工具               | 用途        |
| ------------------ | --------- |
| Visual Studio Code | 程式開發環境    |
| XAMPP              | 本機伺服器環境   |
| Apache             | 網頁伺服器     |
| PHP                | 後端程式開發    |
| MariaDB            | 關聯式資料庫    |
| phpMyAdmin         | 資料庫管理     |
| HTML5              | 網頁結構      |
| CSS3               | 網頁介面設計    |
| JavaScript         | 前端互動功能    |
| TensorFlow\.js     | AI 影像辨識   |
| Chart.js           | 統計圖表      |
| GitHub             | 版本控制與專案管理 |

## 四、系統功能規劃

### 1. 會員管理系統

- 會員註冊與登入
- 個人資料管理
- 歷史通報查詢
- 使用者與管理員權限區分

### 2. AI 影像辨識系統

- 圖片上傳與預覽
- AI 垃圾類型辨識
- 顯示預測信心分數
- 人工確認及修正分類

### 3. 海洋污染通報系統

- 紀錄垃圾照片
- 紀錄發現地點與時間
- 保存 AI 辨識結果
- 追蹤通報處理狀態

### 4. 統計分析系統

- 垃圾種類統計
- 各地區通報數量
- 每月通報趨勢
- 歷史資料篩選

### 5. 管理員後台

- 會員管理
- 污染通報審核
- 垃圾類別管理
- 資料庫備份與還原

## 五、AI 目標辨識類別

| 編號 | 中文名稱 | 英文名稱           |
| -- | ---- | -------------- |
| 01 | 塑膠瓶  | Plastic Bottle |
| 02 | 塑膠袋  | Plastic Bag    |
| 03 | 廢棄漁網 | Fishing Net    |
| 04 | 金屬罐  | Metal Can      |
| 05 | 保麗龍  | Styrofoam      |
| 06 | 玻璃瓶  | Glass Bottle   |

另設人工選項「其他／無法辨識」，避免強制分類。

## 六、資料庫設計

資料庫名稱：`marine_db`

| 資料表         | 功能        |
| ----------- | --------- |
| users       | 會員基本資料    |
| waste_types | 垃圾種類      |
| locations   | 污染通報地點    |
| reports     | 污染通報紀錄    |
| ai_results  | AI 影像辨識結果 |

資料庫將運用 PK、FK、JOIN、GROUP BY、ORDER BY、HAVING、子查詢及正規化等課程知識。

## 七、預計專案目錄

```text
AI-Marine-Waste-Monitoring/
├── index.php
├── login.php
├── register.php
├── dashboard.php
├── report.php
├── history.php
├── config/
│   └── database.php
├── api/
│   ├── reports.php
│   └── statistics.php
├── admin/
│   ├── index.php
│   ├── users.php
│   └── reports.php
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── ai/
│   ├── models/
│   └── recognition.js
├── database/
│   └── marine_db.sql
├── docs/
├── tests/
├── .gitignore
└── README.md
```

## 八、專案開發時程

| 階段      | 開發內容           | 預計時間    |
| ------- | -------------- | ------- |
| Phase 1 | 需求分析及系統設計      | 第 1 週   |
| Phase 2 | XAMPP 環境與資料庫建立 | 第 2 週   |
| Phase 3 | 網頁前端與會員系統      | 第 3 週   |
| Phase 4 | PHP 後端與污染通報功能  | 第 4 週   |
| Phase 5 | AI 影像辨識模型接合    | 第 5～6 週 |
| Phase 6 | 統計分析與管理員後台     | 第 7 週   |
| Phase 7 | 系統測試與專題成果展示    | 第 8 週   |

## 九、開發進度

- [x] 專題主題確認
- [x] 專題簡報製作
- [x] 系統架構規劃
- [x] 資料庫關聯設計
- [x] 開發環境建置
- [x] 資料庫實作
- [x] 前端網頁開發
- [x] PHP 後端開發
- [x] AI 模型訓練與整合
- [x] 統計分析功能
- [x] 系統整合測試
- [x] 正式成果展示

## 十、預期成果

完成一套可在 XAMPP 本機環境執行的 AI 海洋垃圾辨識與污染監測網站，實現影像分類、污染通報、關聯式資料庫管理及統計分析功能。

- AI 污染趨勢預測

## 十二、專案狀態

<img width="1121" height="888" alt="image" src="https://github.com/user-attachments/assets/825044bb-04ff-4cb4-bac9-7ba3ffedee1b" />
<img width="1858" height="927" alt="image" src="https://github.com/user-attachments/assets/024a675c-95dc-4488-9690-bf71115294aa" />
<img width="771" height="553" alt="image" src="https://github.com/user-attachments/assets/799cc189-40cd-44e7-9744-812f8c897cab" />
<img width="748" height="398" alt="image" src="https://github.com/user-attachments/assets/4cad11e7-53d4-44ff-8da4-3b61224c3efe" />
<img width="758" height="351" alt="image" src="https://github.com/user-attachments/assets/b46210b9-b05e-4e6a-8447-1e6d4964d4ea" />
<img width="1863" height="912" alt="image" src="https://github.com/user-attachments/assets/6a5e8e8f-ea82-4ccf-8110-01ceaf5172a3" />
<img width="1304" height="814" alt="image" src="https://github.com/user-attachments/assets/4bf36e15-8071-4f2f-954c-22224a0adec4" />
<img width="1592" height="364" alt="image" src="https://github.com/user-attachments/assets/4041bbc9-92c3-41cd-8f02-c832cf754cc7" />


