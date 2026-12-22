# 架構與資料流

## Runtime 元件

- **Content Script**：在目前分頁執行內容擷取與高亮相關工作。
- **Background Service Worker**：接收 runtime messages，路由至 handlers 和 services；依 Manifest V3 lifecycle 運作，不應視為常駐長程序。
- **Popup、Options、Side Panel**：分別提供快速操作、設定管理與標註資料檢視介面。
- **Shared modules**：依 bundle entry 邊界提供各 runtime 使用的共用能力。

## 保存流程

1. 使用者從 popup 觸發保存。
2. Content Script 擷取目前頁面並執行清理及轉換。
3. 跨 context request 交由 Background handlers，並由 `NotionService` 管理 Notion API operation。
4. `StorageService` 管理 extension storage 與頁面／標註狀態。
5. Background 回傳結果，供 UI 顯示保存狀態。

## 邊界與安全

- Notion API 呼叫由 Background service owner 管理；UI 和 Content Script 不自行建立 Notion SDK request。
- HTML sanitization 由 Content Script 的 centralized sanitizer 負責；不要將 sanitizer 引入不屬於 content bundle 的 runtime。
- Background 可能因 Chrome Service Worker lifecycle 重新啟動；持久狀態應使用既定 storage contract，而非依賴記憶體常駐。
- Chrome extension storage 的 canonical key 與 migration 規則由 storage schema 和 `StorageService` 擁有。

## 進一步閱讀

- [Background architecture](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/BACKGROUND_ARCHITECTURE.md)
- [Content extraction system](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/CONTENT_EXTRACTION_SYSTEM.md)
- [Injection performance architecture](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/INJECTION_PERFORMANCE_ARCHITECTURE.md)
- [MessageHandler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/MessageHandler.js)
- [NotionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/NotionService.js)
- [StorageService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/StorageService.js)
- [Manifest](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json)
