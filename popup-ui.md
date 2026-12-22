# Popup UI

Popup is the short-lived command surface for the current tab. It reads current-page and account/profile state, offers save and related actions, then sends requests to Background. It is not the owner of content extraction, Notion API calls or canonical saved-page state.

```mermaid
sequenceDiagram
    actor User
    participant Popup as popup.js / popupActions
    participant Runtime as Chrome runtime
    participant BG as Background handlers
    participant Tab as Active tab
    participant Notion as NotionService
    User->>Popup: Open extension popup
    Popup->>Popup: Resolve state and available destination
    User->>Popup: Choose save / action
    Popup->>Runtime: sendMessage(action, input)
    Runtime->>BG: route request
    BG->>Tab: inject extraction bundle when required
    Tab-->>BG: content result
    BG->>Notion: create or update Notion page
    BG-->>Popup: normalized status + page URL
```

## Responsibilities

Popup modules separate DOM rendering from action coordination. `popup.js` wires page lifecycle and events; `popupUI.js` renders state; `popupActions.js` resolves active tab, temporary profile choice and account-aware action behavior. The exact controls are defined in `popup.html` and its styles.

Popup is ephemeral: closing it must not lose durable page state. Temporary selection can use session storage, while saved page data and destination state belong to their respective storage services. Async responses should update visible state only when the relevant request is still current.

## Source

- [Popup markup](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popup.html)
- [Popup entry](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popup.js)
- [Popup action orchestration](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popupActions.js)
- [Popup rendering](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popupUI.js)
- [Popup styles](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popup.css)
