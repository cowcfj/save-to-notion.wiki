# Notion 連線與資料

## 授權方式

官方發布版本可使用 Notion OAuth。自行建置或 fork 的版本沒有官方 production OAuth proxy 設定，預設應使用 Internal Integration Token；若要啟用 OAuth，需自行部署並設定 proxy，不能把 client secret 放入 extension。

使用 Internal Integration Token 時，先在 Notion 建立 integration，將 token 輸入擴充功能設定，再把 integration 加入目標 page/database 的 Connections。授權範圍取決於 Notion 中分享給 integration 的內容。

## 保存目標

在設定頁選取可存取的 Notion page 或 database/data source。若目標沒有出現在選單中，確認 integration 已獲得該目標的存取權，並在設定頁重新載入／檢查資料來源。

## Token 與本機資料

授權資料和 extension 設定由 Chrome extension storage 管理。不要在 issue、截圖或公開 log 中貼出 Internal Integration Token、OAuth access token 或私人 Notion 內容。對 storage key、migration 或資料保留行為有技術疑問時，應以 repo storage schema 與 `StorageService` 為準。

## Google Drive 備份

Options 提供 Google Drive 備份與還原。此功能目前標示為測試版：自動備份會上傳本機資料，從雲端還原則由使用者手動啟動並合併資料。若同步容量提示超限，先匯出本機備份，再清理不需要的舊資料。

## 來源

- [README: OAuth 與 Integration Token](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
- [OAuth flow](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/OAUTH_FLOW.md)
- [Storage architecture](https://github.com/cowcfj/save-to-notion/blob/main/docs/specs/STORAGE_ARCHITECTURE.md)
- [Storage schema](https://github.com/cowcfj/save-to-notion/blob/main/.agents/.shared/knowledge/storage_schema.json)
- [Notion API constraints](https://github.com/cowcfj/save-to-notion/blob/main/.agents/.shared/knowledge/notion_constraints.json)
- [Options page](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.html)
- [DriveCloudSyncController](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DriveCloudSyncController.js)
