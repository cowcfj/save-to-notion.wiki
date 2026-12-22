# 功能概覽

## 網頁內容擷取

擴充功能會依頁面結構選擇 extractor，使用一般 DOM/Readability 路徑或網站／框架專用處理。repo 目前包含 Next.js 資料擷取支援，亦維護特定新聞網站的處理邏輯。動態內容可能要先在瀏覽器載入後才會被擷取；結果仍取決於來源頁面可讀取的內容。

擷取內容會清理後轉為 Notion blocks。產品亦會處理文章圖片、封面候選與網站 icon；實際結果視來源頁面提供的 metadata 和資源而定。

## 文字標註

標註使用瀏覽器 CSS Highlight API，透過 Floating Rail 操作顏色與同步。標註狀態可儲存在本機並與 Notion 頁面同步；使用者指南列出目前 UI 提供的顏色及操作方式。

## 模板與設定

設定頁提供保存目標、頁面標題模板及偏好設定。模板支援網頁標題、日期、網域等變數；請以設定頁和 `USER_GUIDE.md` 為準，不要假設存在未列出的自動標籤或批量保存功能。

## Google Drive 備份

設定頁提供 Google Drive 備份／還原能力。使用者指南目前標示此功能為測試版：自動備份上傳本機資料；從雲端還原為手動操作，會將雲端資料合併至本機。資料量達同步上限時，依設定頁指示先匯出備份並清理舊資料。

## 已知限制

- 來源網頁未載入或未暴露的內容無法保證完整擷取。
- Notion API 權限、速率限制與內容限制可能影響保存，細節見 Notion API contract。
- OAuth proxy 為官方發布建置提供；自行建置版本須配置自己的 OAuth proxy，或使用 Internal Integration Token。

## 來源

- [README.md: 產品功能](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
- [USER_GUIDE.md: 使用情境與 Drive 同步限制](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [內容擷取規格](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/CONTENT_EXTRACTION_SYSTEM.md)
- [Floating Rail 實作](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/ui/FloatingRail.js)
- [Drive 同步控制器](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DriveCloudSyncController.js)
