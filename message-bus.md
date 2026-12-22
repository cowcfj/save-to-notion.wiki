# Message Bus

UI pages、Background 和 page content bundle 各自處於不同 execution context。它們用 Chrome extension runtime messaging 傳遞帶 `action` 的 request；Background 的 `MessageHandler` 將 action map 到 handler function，統一處理同步例外、Promise rejection 和 response 格式。

```mermaid
sequenceDiagram
    participant Caller as Popup / Options / Content
    participant Runtime as chrome.runtime
    participant Router as MessageHandler
    participant Handler as Domain handler
    participant Service as Domain service
    Caller->>Runtime: sendMessage({ action, payload })
    Runtime->>Router: onMessage(request, sender)
    Router->>Handler: dispatch by action
    Handler->>Service: validate + execute
    Service-->>Handler: result / error
    Handler-->>Router: response
    Router-->>Caller: { success, data } or formatted error
```

## Routing 與 response

`MessageHandler` 只負責註冊、分派和安全回覆，不應承載完整業務流程。Handlers 再呼叫 service。未註冊 action 會回報失敗；非結構化錯誤會轉成不洩漏內部細節的使用者訊息，而完整診斷留在 log。Async handler 需維持 Chrome listener 的 response-channel contract，避免 Promise 完成後才回覆但 channel 已關閉。

Action 名稱由 shared runtime action modules 集中定義；新增或修改 action 時，檢查 caller、handler registration、message/action contract tests 和 bundle reachability。不要在 UI 裡複製字串 action 名稱形成第二套 registry。

## Page-side bridge

Content runtime message handlers 處理 Background 對 page bundle 的命令，例如初始化或高亮互動。這條路徑和 Popup 發起的 save request 共享 Chrome runtime transport，但其 payload、執行 context 和可用 API 不相同。

## Source

- [MessageHandler](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/MessageHandler.js)
- [Shared runtime actions](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/shared/runtimeActions.js)
- [Content runtime handlers](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/runtimeMessageHandlers.js)
- [Background registration](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background.js)
- [MessageHandler tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/unit/background/handlers)
