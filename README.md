# Rabi-Ribi 官方網站

## 專案結構

```
rabi-ribi-website/
├── index.html              # 首頁
├── anniversary.html        # 十周年紀念頁面
├── news.html              # 最新消息頁面
├── store.html             # 官方商店頁面
├── community.html         # 社群頁面
├── about.html             # 關於頁面
├── css/
│   ├── style.css          # 主要樣式檔
│   └── mobile-menu.css    # 手機選單樣式
├── js/
│   └── main.js            # 主要 JavaScript 檔案
├── images/
│   ├── banner/            # 橫幅圖片
│   ├── logo/              # Logo 圖片
│   ├── gallery/           # 畫廊圖片
│   └── icons/             # 圖示
└── includes/
    ├── header/
    │   └── header.html    # 頁首模板
    └── footer/
        └── footer.html    # 頁尾模板
```

## 功能說明

### 已實作功能
- 響應式網頁設計
- 模組化 header/footer (使用 JavaScript 載入)
- 手機版漢堡選單
- 基礎 CSS 樣式系統
- 工具函數 (日期格式化、表單驗證等)

### CSS 變數
```css
--primary-color: #FF69B4    /* 主色調 (粉紅) */
--secondary-color: #87CEEB  /* 次色調 (天藍) */
--accent-color: #FFD700     /* 強調色 (金黃) */
--text-color: #333          /* 文字顏色 */
--bg-color: #FFF            /* 背景色 */
--header-height: 80px       /* 頁首高度 */
```

## 使用說明

### 開發環境
1. 直接用瀏覽器開啟 HTML 檔案
2. 或使用本地伺服器 (如 Live Server)

### 添加新頁面
1. 複製現有 HTML 檔案
2. 修改內容區塊
3. 更新導航選單連結

### 修改樣式
- 全域樣式：編輯 `css/style.css`
- 手機選單：編輯 `css/mobile-menu.css`
- CSS 變數可在 `style.css` 的 `:root` 區塊修改

### 添加圖片
- Logo: `images/logo/`
- 橫幅: `images/banner/`
- 畫廊: `images/gallery/`
- 圖示: `images/icons/`

## 注意事項

1. **圖片路徑**：所有圖片路徑都使用相對路徑
2. **Include 載入**：header 和 footer 使用 JavaScript 動態載入
3. **響應式斷點**：主要斷點設定在 768px
4. **瀏覽器支援**：支援現代瀏覽器 (Chrome, Firefox, Safari, Edge)

## 待開發功能

- [ ] 十周年特別活動內容
- [ ] 新聞系統 (可考慮使用 JSON 資料)
- [ ] 商店商品展示
- [ ] Discord 整合
- [ ] 多語言支援
- [ ] SEO 優化
- [ ] 效能優化 (圖片壓縮、快取等)

## 版本紀錄

- v1.0.0 (2025-01-16)
  - 初始專案架構建立
  - 基礎 HTML/CSS/JS 檔案
  - 響應式設計實作
