# Security 與 Sanitization

The extension processes untrusted page HTML and image URLs, handles Notion credentials, and crosses multiple Chrome contexts. Security depends on keeping those boundaries explicit: sanitize page-derived HTML in the DOM-capable content runtime, validate URLs, avoid leaking provider detail to UI, and keep credentials out of logs and public diagnostics.

```mermaid
flowchart LR
    Untrusted[Page HTML / URLs] --> Extract[Content extraction]
    Extract --> Sanitize[DOMPurify + sanitizer policy]
    Sanitize --> Convert[Notion block conversion]
    Convert --> Handler[Background handler]
    Handler --> Provider[Notion API]
    Provider --> ErrorSanitize[Provider error sanitization]
    ErrorSanitize --> UI[User-safe response]
    Handler --> LogSanitize[Log URL / sensitive-value sanitization]
    LogSanitize --> Logs[Diagnostic logs]
```

## HTML and URL handling

`htmlSanitizer.js` uses DOMPurify and DOM APIs, so it belongs in the content bundle and must not become a Background dependency. Sanitization occurs at extraction/conversion boundaries as defense in depth. URL-bearing content is constrained to accepted protocols and media types; image collection has its own URL normalization and validation path.

## Credential and error handling

OAuth client secrets belong on a proxy, never in the extension bundle. Notion tokens and account tokens must not be logged or attached to public Issue reports. Handlers normalize unexpected errors before returning them to UI; provider details that help debugging should be sanitized and kept in controlled logs.

## Permission and injection boundary

The Manifest declares required Chrome permissions and page access. Heavy content logic is injected through `InjectionService` rather than eagerly loaded into every page. Restricted browser pages may reject injection; those are expected capability boundaries, not a reason to broaden permissions indiscriminately.

## Source

- [HTML sanitizer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/sanitizers/htmlSanitizer.js)
- [Content conversion boundary](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/converters/DomConverter.js)
- [Image URL utilities](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/imageUtils.js)
- [InjectionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/InjectionService.js)
- [Error sanitizer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/ApiErrorSanitizer.js) · [Log sanitizer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/LogSanitizer.js)
- [Manifest permissions](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json)
