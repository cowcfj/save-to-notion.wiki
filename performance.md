# 效能與注入

Performance work is shaped by the user-visible cost of touching every page and the bundle cost of shipping code into a tab. The project separates a small preloader from the full content bundle, injects heavy extraction/highlighter code on demand, and batches or caches repeated DOM work in the content runtime.

```mermaid
flowchart LR
    Tab[Eligible HTTP(S) page] --> Preloader[Small preloader IIFE]
    Preloader -->|Ctrl/Cmd+S action| Background[Background]
    User[User starts save / highlight] --> Background
    Background --> Injection[InjectionService]
    Injection --> Bundle[Content bundle + Highlighter]
    Preloader <-->|DOM cache event bridge| Bundle
    Bundle --> Query[Cached DOM queries]
    Query --> Batch[Batch image / content work]
    Batch --> Result[Structured result]
```

## Bundle strategy

Preloader is independently built and kept lightweight. The content bundle contains the DOM-dependent extraction and highlighter runtime and is injected when the user requests page work. This reduces eager work and keeps Background free of DOM-only modules. Rollup assertions enforce the single-IIFE content boundary; see [Build and package](build-and-packaging).

## In-page work

`PerformanceOptimizer` provides cached selector queries and batch processing helpers used by extraction/image paths. Cache validity and lifecycle matter because DOM nodes can become stale after page mutation. Keep optimization inside measured hot paths, preserve correct query scope, and avoid converting a convenience cache into a source of truth.

Injection can fail on restricted schemes or closed tabs. `InjectionService` distinguishes those browser constraints from bundle load / ping failures and reports actionable errors. Do not solve a slow or restricted page by eagerly injecting all modules on every navigation.

## Source

- [Preloader](https://github.com/cowcfj/save-to-notion/blob/main/scripts/performance/preloader.js)
- [PerformanceOptimizer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/performance/PerformanceOptimizer.js)
- [InjectionService](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/InjectionService.js)
- [Preloader Rollup target](https://github.com/cowcfj/save-to-notion/blob/main/rollup/preloader.config.mjs) · [Content target](https://github.com/cowcfj/save-to-notion/blob/main/rollup/content.config.mjs)
- [Injection and bundle contract tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/contract)
