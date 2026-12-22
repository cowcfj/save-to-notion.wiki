# Authentication 與 OAuth

此 repo 有兩種不要混為一談的認證邊界：Notion integration 授權 extension 存取 Notion，以及 Save to Notion account session（例如 account-gated features / Drive）。Notion OAuth 的 token lifecycle 不等於 extension account login。

```mermaid
sequenceDiagram
    participant UI as Options / Onboarding
    participant Identity as chrome.identity
    participant Proxy as Configured OAuth proxy
    participant Complete as OAuth completer
    participant Store as chrome.storage.local
    UI->>Identity: launchWebAuthFlow(authorize URL + state)
    Identity-->>UI: callback URL
    UI->>UI: validate callback and CSRF state
    UI->>Proxy: exchange authorization code
    Proxy-->>UI: token data
    UI->>Complete: validate token response
    Complete->>Store: save Notion auth mode and token state
    UI-->>UI: refresh connected / datasource view
```

## Build-specific availability

官方 release 可帶有官方 OAuth proxy 設定。公開 source 的一般自建 build 不含該 production proxy，OAuth UI 會依 build config 決定是否啟用；fork 若需要 OAuth，必須配置自己的 proxy。不可把 OAuth client secret 放進 extension bundle。Internal Integration Token 是另一條支援的連線方式。

## Security and lifecycle

Initiation creates and stores a CSRF `state`, validates the callback URL and returned state, and only then accepts the authorization code. The completion step exchanges the code, validates token data and persists token fields through the auth owner. API access / refresh behavior belongs to `notionAuth` helpers; callers should not duplicate refresh logic or log token material.

Account authentication uses separate modules and session state. Keep account callback handling and Notion OAuth callbacks distinct in UI and diagnostics.

## Source

- [Notion OAuth initiator](https://github.com/cowcfj/save-to-notion/blob/main/scripts/auth/notionOAuthInitiator.js)
- [Notion OAuth completer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/auth/notionOAuthCompleter.js)
- [Notion auth utilities](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/notionAuth.js)
- [Account auth handler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/accountAuthHandler.js)
- [Options auth manager](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/AuthManager.js)
- [OAuth build configuration](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/env/build.example.js)
