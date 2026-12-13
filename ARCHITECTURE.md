# 專案架構文件 — 抹茶生日卡與小手帳

## 1. 系統概述

- **專案名稱**：`birthday-card`（抹茶生日卡與小手帳）
- **目標**：以零建置、單一靜態 HTML 檔案的方式呈現互動式生日卡片與日常美食紀錄手帳，並部署至公開 HTTPS 網址供手機與桌面瀏覽器隨時開啟。
- **核心功能**：
  - 互動式生日賀卡拆信動畫與花瓣慶祝效果
  - 月曆式手帳檢視（支援切換月份、跳回今日、鍵盤方向鍵瀏覽日期）
  - 紀錄新增、編輯、刪除與照片上傳（儲存於使用者裝置瀏覽器本機）
  - Hash 路由切換卡片視圖與手帳視圖（`#journal`）
- **非功能性需求**：行動裝置優先（RWD）、離線/弱網友善、無後端依賴、隱私保護（資料不離開使用者裝置）。

## 2. 技術棧

- **前端**：原生 HTML5、CSS3、Vanilla JavaScript (ES6+)
- **圖示與靜態資源**：內嵌 Base64 PNG（`apple-touch-icon` 與 `favicon`），避免額外網路請求
- **本機資料持久化**：瀏覽器 `IndexedDB`（另保留舊版資料遷移邏輯）
- **託管與部署**：GitHub Pages（`https://st-beam.github.io/birthday-card/`）

## 3. 前端架構

```text
birthday-card/
├── index.html         # 完整單頁應用（結構、樣式、互動邏輯與內嵌圖示）
├── ARCHITECTURE.md    # 系統架構文件
└── README.md          # 專案說明與部署資訊
```

- **視圖切換**：透過 `location.hash`（預設賀卡，`#journal` 為手帳）控制顯示區塊與焦點管理。
- **狀態管理**：以記憶體陣列 `records` 同步 `IndexedDB` 讀寫結果，每次資料異動後重繪月曆與當日清單。
- **無障礙設計**：支援鍵盤焦點提示、語意化 ARIA 屬性與 `prefers-reduced-motion` 減動模式。

## 4. 後端與資料流

- 本專案為純靜態前端應用，無自建後端伺服器或外部資料庫。
- 資料流：`使用者操作 → 表單驗證 → IndexedDB 本機儲存 → 更新畫面狀態`。
- `navigator.serviceWorker.register("./sw.js")` 目前具備錯誤吞沒保護（`.catch(() => {})`），若未來需要完整離線 PWA 快取，可再補上 `sw.js` 與 `manifest.webmanifest`。

## 5. 部署架構

- **平台**：GitHub Pages
- **來源分支**：`main` 分支根目錄（`/`）
- **存取協議**：強制 HTTPS
- **公開網址**：`https://st-beam.github.io/birthday-card/`

## 6. 安全性策略

- 無後端 API、無伺服器端個資蒐集，所有手帳紀錄與照片僅存於使用者瀏覽器本機 `IndexedDB`。
- 無第三方 CDN 腳本依賴，降低供應鏈與 XSS 外部腳本風險。
- 透過 GitHub Pages 提供 HTTPS 安全連線。

## 7. 未來擴展建議

- 若需支援完整 PWA「加入主畫面」離線快取，可補上 `sw.js` 與 Web App Manifest。
- 若需跨裝置備份或轉移紀錄，可新增 JSON 匯出／匯入功能。
