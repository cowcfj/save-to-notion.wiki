# Notion 連線與資料

## 授權方式與可見功能

官方發布版本可使用 Notion OAuth。自建或 fork 的 build 沒有官方 production OAuth proxy 設定，預設可使用 Internal Integration Token；自行啟用 OAuth 時必須部署自己的 proxy，不能將 client secret 打包進 extension。流程細節見[Authentication 與 OAuth](authentication-oauth)。

使用 Internal Integration Token 時，在 Notion 建立 integration、將 token 輸入 Options，並把 integration 加入目標 page 或 database 的 Connections。Extension 只能列出或寫入已授權的目標。

## 資料來源和保存目標

Options 會搜尋目前 token 可存取的 Notion 資料來源。新版 Notion database 可包含 data source；因此 UI 選擇的目標識別與 page 的 parent 設定由 Background / destination resolver 處理。多個保存目標可透過 destination profiles 切換，見[profiles 與 title template](destinations-and-templates)。

若清單中沒有預期目標，先確認 Notion Connections 權限，再重新載入選項；也可以依[USER_GUIDE](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)手動提供目標 ID。

## 保存資料流

Content bundle 產生 blocks 與 page metadata；Background 根據所選 profile 組出 Notion parent 和 properties，再呼叫 Notion API。成功後本機保存 page mapping，讓後續標註和 Side Panel 能找到對應頁面。標註同步會更新 page 內的 highlights section，而不是重建整份文章。

```mermaid
flowchart LR
    Page[Extracted content + metadata] --> Handler[save handler]
    Profile[Destination profile] --> Handler
    Handler --> Build[NotionService.buildPageData]
    Build --> Create[createPage]
    Create --> Append[append blocks in batches]
    Append --> Persist[StorageService page state]
    Persist --> Highlight[Later highlight sync]
```

## Token、storage 與隱私

Token 與 page metadata 存放於 Chrome extension storage。不要把 Internal Integration Token、OAuth token、私人 Notion URL 或頁面內容貼到 Issue 或公開 log。儲存和舊資料相容行為由[Storage subsystem](storage-and-migration)說明；API 的 request / retry / block 流程見[Notion API](notion-api)。

## Source

- [Notion API config](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/extension/notionApi.js) · [NotionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/NotionService.js)
- [Save handlers](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/saveHandlers.js) · [Options data source manager](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DataSourceManager.js)
- [Profile resolver](https://github.com/cowcfj/save-to-notion/blob/main/scripts/destinations/ProfileResolver.js)
