# Notion Smart Clipper Wiki

Save to Notion（Notion Smart Clipper）是一款以 Manifest V3 建構的 Chrome extension：它在瀏覽器端理解頁面、轉換成 Notion blocks，並把網頁標註連回保存的 Notion page。這份 Wiki 不只列功能，也把每個 runtime boundary、資料流、bundle 和維護方式拆開說明。

![Save to Notion 網頁保存介面](https://raw.githubusercontent.com/cowcfj/save-to-notion/main/promo-images/image1-main-feature1280.jpg)

## 從哪裡開始

- 想先使用：看[快速開始](quick-start)，再看[功能地圖](features)與[Notion 連線](notion-integration)。
- 想理解系統：從[專案總覽](overview)和[整體架構](architecture)開始，再沿著[保存資料流](content-extraction)閱讀。
- 想開發或除錯：查看[Background runtime](background-runtime)、[message bus](message-bus)、[build 與 package](build-and-packaging)及[測試與 CI](testing)。

## 系統導覽

| 領域 | 入口 |
| --- | --- |
| 擷取 | [Content extraction](content-extraction)、[Next.js 支援](nextjs-extraction)、[圖片處理](image-pipeline) |
| Notion 與資料 | [Notion API](notion-api)、[保存目標與標題模板](destinations-and-templates)、[Storage 與 migration](storage-and-migration) |
| 互動 | [文字標註](highlighting)、[Popup](popup-ui)、[Options 與 onboarding](options-and-onboarding)、[Side Panel](sidepanel) |
| 外部服務 | [OAuth](authentication-oauth)、[Google Drive sync](drive-sync) |
| 工程 | [安全邊界](security)、[效能與注入](performance)、[開發環境](development)、[貢獻](contributing) |

## Repository

- [GitHub source](https://github.com/cowcfj/save-to-notion)
- [README](https://github.com/cowcfj/save-to-notion/blob/main/README.md) · [USER_GUIDE](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [Releases](https://github.com/cowcfj/save-to-notion/releases)
- 架構入口：[manifest.json](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json) · [background entry](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background.js) · [content entry](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/index.js)
