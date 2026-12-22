# 架構與資料流

## 執行環境分層

Manifest 將 extension 拆成 Background Service Worker、Popup、Options、Side Panel 和 page-side scripts。它們不是一個共享 DOM 的單頁應用：跨 context 工作透過 Chrome runtime messaging，對頁面 DOM 的操作則留在 injected content bundle。

```mermaid
flowchart TB
    Manifest[manifest.json]
    Manifest --> SW[Background MV3 service worker]
    Manifest --> Pages[Popup / Options / Side Panel]
    Manifest --> Preloader[Lightweight preloader]
    Pages <-->|chrome.runtime messages| SW
    Preloader -->|Ctrl/Cmd+S runtime action| SW
    SW --> Inject
    Inject --> Content[content.bundle.js IIFE]
    Preloader <-->|DOM cache event bridge| Content
    Content --> Extract[Extract + sanitize + convert]
    Content --> Rail[Floating Rail / Highlighter]
    SW --> Notion[NotionService]
    SW --> Storage[StorageService]
    Notion --> API[Notion API]
    Storage --> Local[chrome.storage]
```

### 為什麼重型程式碼按需注入

Preloader 透過 Manifest 在符合條件的 HTTP(S) tab 載入，負責快捷鍵、少量 DOM 預熱和事件緩衝。它會把快捷鍵 action 送到 Background；主 Content bundle 需要時由 Background 注入，並透過 custom event bridge 接收 preloader cache。這避免把完整 extraction library 當作常駐 page script。該邊界也由 Rollup single-IIFE 和 package contract checks 保護。

### 保存請求的 ownership

1. UI 發送語意化 action，Background handler 驗證並編排工作。
2. `InjectionService` 把 content bundle 放入目標 tab；Content entry 擷取及轉換頁面。
3. Background 的 `NotionService` 執行外部 API request，`StorageService` 保存頁面與標註狀態。
4. Handler 把統一結果回傳至呼叫 UI；Notion I/O 不由 Popup 或內容頁自行發出。

## Runtime constraints

- Manifest V3 service worker 可被 Chrome 暫停／重建；持久狀態由 storage owner 管理，不依賴 worker 全程常駐。
- Page DOM API 和 DOMPurify sanitizer 留在 content bundle；Background 不承擔 DOM 清理工作。
- Background 是 Notion API 與跨 tab 協調的 owner；page-side 元件只回報內容或請求操作。
- Rollup 對不同 runtime 產生不同格式，不能把某 bundle 的依賴任意搬到其他 entry。

## 深入頁面

- [Background runtime](background-runtime) · [Message bus](message-bus) · [安全邊界](security)
- [Content extraction](content-extraction) · [Storage 與 migration](storage-and-migration) · [Build 與 package](build-and-packaging)

## Source

- [Manifest](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json) · [Background composition root](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background.js)
- [MessageHandler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/MessageHandler.js) · [InjectionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/InjectionService.js)
- [Preloader](https://github.com/cowcfj/save-to-notion/blob/main/scripts/performance/preloader.js) · [Content entry and cache bridge](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/index.js)
- [Rollup target composition](https://github.com/cowcfj/save-to-notion/blob/main/rollup/all.config.mjs)
