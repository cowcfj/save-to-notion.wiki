# Notion API

`NotionService` is the API boundary for page creation, block operations and highlight updates. Save handlers prepare the page inputs, then delegate provider I/O; UI and content extraction do not construct Notion SDK requests. The API version is centralized in `scripts/config/extension/notionApi.js` so request behavior and data model stay aligned.

```mermaid
sequenceDiagram
    participant Handler as save / notion handler
    participant Service as NotionService
    participant Builder as page + block builder
    participant API as Notion API
    Handler->>Service: createPage(pageData, allBlocks)
    Service->>Builder: normalize parent / properties / blocks
    Builder-->>Service: provider payload
    Service->>API: create page
    API-->>Service: page id / response
    loop remaining block batches
        Service->>API: append children
        API-->>Service: append result
    end
    Service-->>Handler: normalized result
    Handler->>Service: persist page state after success
```

## Responsibilities

- Build page parent and properties from the selected destination profile and extracted metadata.
- Create the page, append large block collections in batches, and report partial outcomes.
- Read/delete existing children when refreshing page content or replacing the highlights section.
- Retry retriable provider failures and rate-limit responses using the service policy.
- Sanitize provider errors before returning them to UI; detailed diagnostics belong in logs.

Conversion is split across content-side `DomConverter` and Background-side Notion operations. Keep block conversion tests with the converter; keep API retry and operation behavior in `NotionService` owner suites. Do not duplicate API version or provider limits in a caller.

## Source

- [NotionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/NotionService.js)
- [Notion API configuration](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/extension/notionApi.js)
- [Notion request handlers](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/notionHandlers.js)
- [Page save flow](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/saveHandlers.js)
- [Block converter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/converters/DomConverter.js)
- [NotionService tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/unit/background/services)
