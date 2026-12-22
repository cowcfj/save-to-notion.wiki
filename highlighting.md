# Text Highlighting

Highlighting is a page-local interaction system plus a persisted record that can be synchronized with Notion. The core engine serializes selected `Range` information, coordinates style and interaction modules, restores marks when the page is revisited, and delegates persistence through a storage gateway. The Floating Rail is the current primary UI; it is intentionally separated into state, rendering and runtime-action modules.

![Floating Rail 標註功能](https://raw.githubusercontent.com/cowcfj/save-to-notion/main/promo-images/image2-highlight-feature1280.jpg)

```mermaid
flowchart LR
    Selection[User text selection] --> Rail[Floating Rail]
    Rail --> Manager[HighlightManager]
    Manager --> Range[serializeRange]
    Manager --> Style[StyleManager / CSS Highlight API]
    Manager --> Store[HighlightStorage]
    Store --> Gateway[HighlightStorageGateway]
    Gateway -->|runtime message| Background[Background highlight handler]
    Background --> Storage[StorageService]
    Rail -->|sync action| Notion[NotionService highlight section]
```

## Rendering versus persistence

CSS Highlight API paints text ranges without wrapping or rewriting every selected text node. `Range.js` stores enough positional information for restoration; restoration can search/retry when the document changed. `HighlightManager` coordinates the core and delegates click / selection interaction to `HighlightInteraction`.

`FloatingRailState` owns tab-scoped UI state such as collapsed, expanded and highlighting modes, selected color and dismissal. `FloatingRailUI` applies visual state; `FloatingRailRuntime` performs save-status checks, Notion sync and Side Panel actions. This separation makes UI state independent of the saved page record.

## Persistence and sync behavior

Local highlights use the highlight storage owner. The gateway prefers a Background message so page-state writes can share Background locking; a compatibility fallback exists when the worker cannot serve the request. Syncing to Notion updates the page's highlight section. A local render succeeding does not by itself prove the Notion sync succeeded.

## Source

- [HighlightManager](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightManager.js) · [Range](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/Range.js)
- [HighlightInteraction](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightInteraction.js)
- [HighlightStorage](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightStorage.js) · [Storage gateway](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/core/HighlightStorageGateway.js)
- [FloatingRail](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/ui/FloatingRail.js) · [Rail state](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/ui/FloatingRailState.js)
- [Rail runtime actions](https://github.com/cowcfj/save-to-notion/blob/main/scripts/highlighter/ui/FloatingRailRuntime.js)
