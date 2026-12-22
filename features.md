# 功能概覽

![網頁文字標註與 Floating Rail](https://raw.githubusercontent.com/cowcfj/save-to-notion/main/promo-images/image2-highlight-feature1280.jpg)

## 擷取並保存

extension 先判斷頁面形態，再使用 Next.js 專用資料解析或標準 Readability / Markdown / DOM path。正文、metadata、圖片與部分網站特有 block 會被轉成 Notion block payload。入口和 fallback 見[Content extraction](content-extraction)及[Next.js extraction](nextjs-extraction)。

## 原頁面標註與 Notion 同步

Floating Rail 讓使用者在來源頁面標記選取文字；`Range` 序列化定位資料，CSS Highlight API 呈現視覺效果。標註保存在本機，並可更新 Notion page 中的專屬 highlights 區段。不是以包裹文字節點的方式重寫整份 DOM。詳見[highlighting subsystem](highlighting)。

## 保存目標與呈現

Options 管理 Notion auth、data source、destination profiles、標題格式和偏好。標題模板與保存目標是兩種不同設定：前者格式化 page title，後者決定 Notion parent。Popup、Options、Side Panel 的邊界見[介面架構](popup-ui)、[Options](options-and-onboarding)及[Side Panel](sidepanel)。

## Google Drive 備份

Drive sync 目前以 Beta 形式提供。自動同步是本機快照上傳，不是背景下載；restore 由使用者在 Options 手動啟動，並合併雲端和本機資料。衝突或容量問題的處理見[Drive sync](drive-sync)與[USER_GUIDE](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)。

## 功能邊界

- Extension 只能整理瀏覽器當前可取得的 DOM／資料；未載入或受存取控制的內容不保證可擷取。
- Notion 端需授權 integration 到目標，request 亦受 API response、rate limit 和 block validation 影響。
- 官方 OAuth build 與自行建置版本的設定不同；fork 不應依賴未公開的官方 proxy。

## Source map

- [ContentExtractor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ContentExtractor.js) · [ImageCollector](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ImageCollector.js)
- [HighlightManager](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightManager.js) · [FloatingRail](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/ui/FloatingRail.js)
- [Destination profiles](https://github.com/cowcfj/save-to-notion/blob/main/scripts/destinations/ProfileManager.js) · [Drive controller](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DriveCloudSyncController.js)
