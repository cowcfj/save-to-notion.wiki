# 產品概覽

Save to Notion 不是把整頁 HTML 原封不動送到 Notion。它先在目前 tab 的 page context 讀取 DOM 或 framework data，整理 metadata、正文和圖片，再把結果交給 Background 對 Notion API 執行建立／更新。保存後的網頁文字也可在原頁面上標註，並同步到對應 Notion page。

## 一次保存的路徑

```mermaid
sequenceDiagram
    actor User
    participant Popup
    participant BG as Background Service Worker
    participant Tab as Current tab
    participant Content as Content bundle
    participant Notion as Notion API
    participant Store as chrome.storage
    User->>Popup: Save current page
    Popup->>BG: runtime message (save action)
    BG->>Tab: inject / execute extraction
    Tab->>Content: extractPageContent()
    Content-->>BG: blocks + metadata + images
    BG->>Notion: create page and append blocks
    BG->>Store: persist page mapping / state
    BG-->>Popup: result and page URL
```

關鍵是責任分離：Content bundle 擁有 DOM 擷取和轉換，Background 擁有授權、Notion request、資料一致性及跨頁面協調。MV3 service worker 可能被 Chrome 停止再啟動，因此跨生命週期資料必須落在 extension storage，而不是假設 Background module memory 永遠存在。

## 主要子系統

- 擷取：`ContentExtractor` 選擇 Next.js 或標準 DOM/Readability/Markdown 路徑；`ConverterFactory` 和 `DomConverter` 產生 Notion blocks。
- 執行協調：`MessageHandler` 將 action 分派到 save、highlight、migration、Notion、Drive 等 handlers。
- 外部 I/O：`NotionService` 封裝 Notion API 操作；`StorageService` 和 destination repository 管理本機狀態。
- 使用者介面：Popup 負責當前頁操作，Options 負責設定，Side Panel 檢視保存項目和標註。
- Page UI：Highlighter 以 Floating Rail 提供標註互動；重型 content bundle 由 Background 按需注入。

## 閱讀路徑

- 使用者： [快速開始](quick-start) → [功能概覽](features) → [Notion 連線與資料](notion-integration)。
- 開發者： [整體架構](architecture) → [Content extraction](content-extraction) → [Background runtime](background-runtime) → [Build 與 package](build-and-packaging)。

## Source

- [Manifest V3 declaration](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json)
- [Background composition root](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background.js)
- [Content bundle entry](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/index.js)
- [Page content conversion](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/converters/ConverterFactory.js)
