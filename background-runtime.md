# Background Runtime

Background 是 MV3 extension 的協調層，不是永遠常駐的應用伺服器。`scripts/background.js` 建立 service instances、把依賴注入 handlers，再由 `MessageHandler` 接收 extension runtime messages。每個 handler 聚焦某類流程，service 才擁有 Notion request、tab injection、storage 或 migration 等副作用。

```mermaid
flowchart TB
    Entry[background.js] --> Services[Service instances]
    Entry --> Router[MessageHandler]
    Router --> Save[saveHandlers]
    Router --> Highlight[highlightHandlers]
    Router --> Migration[migrationHandlers]
    Router --> Notion[notionHandlers]
    Router --> Drive[driveSyncHandlers]
    Save --> Tab[TabService]
    Save --> Inject[InjectionService]
    Save --> Page[PageContentService]
    Save --> API[NotionService]
    Highlight --> Storage[StorageService]
    Migration --> MigrationService[MigrationService]
    Drive --> Snapshot[Drive snapshot client]
```

## Lifecycle 設計

Chrome 可停止並重建 service worker。Module-level singleton 在同一次 worker 執行期間可協調 handler，但不能當成跨 restart 的 durable state。頁面資料、token、profile 和標註狀態需經各自 storage owner 讀寫；長時間排程使用 Chrome alarms，而不是依賴常駐 timer。

## Service boundaries

- `InjectionService` 對 tab 執行 script injection，並處理受限 URL、tab 消失和載入失敗等情況。
- `PageContentService` 將頁面擷取結果整理給 save flow。
- `NotionService` 集中 Notion API operations、batching、retry 和 provider error normalization。
- `StorageService` 管理頁面與 highlight state 的讀寫及併發保護。
- `MigrationService` 與 scanner/executor 協作處理既有資料格式。

若新增跨 context 能力，從 action contract、handler、service owner 到 contract tests 一起追蹤；不要讓 Popup 或 page script 繞過 Background 直接持有另一個 domain 的副作用。

## 相關頁面

- [Message bus](message-bus) · [Storage 與 migration](storage-and-migration) · [Notion API](notion-api)
- [Build 與 package](build-and-packaging) · [Drive sync](drive-sync)

## Source

- [Background entry](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background.js)
- [MessageHandler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/MessageHandler.js)
- [InjectionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/InjectionService.js) · [TabService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/TabService.js)
- [PageContentService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/PageContentService.js) · [NotionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/NotionService.js)
- [StorageService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/StorageService.js) · [MigrationService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/MigrationService.js)
