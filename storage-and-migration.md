# Storage 與 Migration

Storage 是跨 MV3 worker lifecycle 保存 extension state 的持久邊界。`StorageService` 封裝 Chrome local storage 的 page state 和 highlights 讀寫；destination profile、OAuth、偏好設定和 Drive metadata 則由各自 owner 管理。呼叫端不應自行拼接 canonical storage key 或繞過 owner 寫入。

```mermaid
flowchart LR
    Caller[Save / Highlight / Options] --> Owner[Domain storage owner]
    Owner --> Normalize[Normalize URL / resolve alias]
    Normalize --> Lock[Per-page serialized update]
    Lock --> Local[chrome.storage.local]
    Local --> ReadUpgrade[Compatible read / upgrade]
    ReadUpgrade --> State[Canonical page state]
    Legacy[Legacy localStorage data] --> Scanner[Migration scanner]
    Scanner --> Executor[Migration executor]
    Executor --> Owner
```

## Page identity and concurrent updates

Page content and highlights are related state. URL normalization and stable URL aliases let equivalent page URLs resolve to the same saved record. `StorageService` serializes read-modify-write operations per canonical page context so simultaneous save and highlight actions do not silently overwrite one another. Highlight lookup also understands older formats during compatibility reads; writes should target the current owner path.

## Migration path

Background migration services scan stored records and schedule/coordinate legacy conversion; the standalone migration executor is packaged separately from the MV3 Background entry. Keep migration idempotent and preserve existing user data when changing formats. Tests under storage, migration and highlighter owners cover old-format reads, alias resolution and clear/update behavior.

## Failure and fallback

Chrome storage unavailability is handled at the owner boundary. The highlighter gateway can attempt a Background write and has a compatibility fallback; fallback behavior is not a second preferred write API. For debugging, check whether a failure occurred during key resolution, storage access, migration, or Notion synchronization.

## Source

- [StorageService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/StorageService.js)
- [Highlight storage gateway](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightStorageGateway.js)
- [Highlight lookup resolver](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightLookupResolver.js)
- [Migration service](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/MigrationService.js) · [Migration scanner](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/StorageMigrationScanner.js)
- [Migration executor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/legacy/MigrationExecutor.js)
- [Storage owner tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/unit/background/services)
