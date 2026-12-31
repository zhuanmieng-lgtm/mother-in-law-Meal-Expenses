# 三餐記帳本（Meal-Costs）

記錄早餐、午餐、晚餐與點心花費的手機網頁 App（PWA）。

## 功能

- 新增／編輯／刪除紀錄（日期、餐別、金額、備註）
- 今日花費、本月花費、本月餐別統計
- 資料保存在手機瀏覽器（localStorage），不需登入
- 可匯出 CSV 備份
- 可安裝到 Android 主畫面，支援離線開啟

## 使用方式

用手機 Chrome 開啟 GitHub Pages 網址，點選單中的「安裝應用程式」即可加到主畫面。

## 檔案

- `index.html` — App 本體
- `manifest.json` — PWA 設定
- `sw.js` — 離線快取（Service Worker）
- `icon.svg`、`icon-192.png`、`icon-512.png` — App 圖示
