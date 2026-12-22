# Side Panel

The Side Panel is a persistent inspection surface for saved-page and highlight state, separate from Popup's quick command flow. Chrome declares its default path in the extension manifest; page modules split storage access, transformations, current view, unsynced view and rendering.

```mermaid
flowchart LR
    User[Current tab / Floating Rail] --> Open[Open Side Panel action]
    Open --> Chrome[chrome.sidePanel]
    Chrome --> Page[sidepanel.html]
    Page --> Entry[sidepanel.js]
    Entry --> Storage[sidepanel-storage]
    Storage --> Transform[sidepanel-data-transforms]
    Transform --> Current[Current saved page view]
    Transform --> Unsynced[Unsynced highlights view]
    Current --> UI[sidepanelUI]
    Unsynced --> UI
    UI --> Sync[Background / Notion sync action]
```

## Read model

Side Panel reads canonical page state and legacy-compatible highlight data through its storage adapter, then shapes it for the UI. It is a reader / workflow surface, not an alternate Notion API client. When storage changes, preserve the shared lookup contract so Popup, Background and Side Panel agree on the page associated with a URL.

The UI distinguishes current page records from annotations that still need synchronization. A locally visible highlight and a successfully synced Notion section are different states; refresh and error handling should preserve that distinction.

## Source

- [Manifest side panel registration](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json)
- [Side Panel entry](https://github.com/cowcfj/save-to-notion/blob/main/pages/sidepanel/sidepanel.js)
- [Storage adapter](https://github.com/cowcfj/save-to-notion/blob/main/pages/sidepanel/sidepanel-storage.js)
- [View transforms](https://github.com/cowcfj/save-to-notion/blob/main/pages/sidepanel/sidepanel-data-transforms.js)
- [Current and unsynced views](https://github.com/cowcfj/save-to-notion/blob/main/pages/sidepanel/sidepanel-current-view.js) · [UI](https://github.com/cowcfj/save-to-notion/blob/main/pages/sidepanel/sidepanelUI.js)
