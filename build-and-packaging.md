# Build 與 Package

Rollup 不是把全 repo 打成一個 bundle。每個 target 對應不同 Chrome execution context，並用 output-boundary plugins 防止 incompatible dependency 或多檔輸出意外跨界。

```mermaid
flowchart LR
    Sources[ESM source modules] --> All[rollup/all.config.mjs]
    All --> BG[Background: dist/scripts/background.js<br/>ES module]
    All --> Pages[Popup / Options / Side Panel<br/>ES modules + shared chunks]
    All --> Content[dist/content.bundle.js<br/>single IIFE]
    All --> Preloader[dist/preloader.js<br/>single IIFE]
    All --> Migration[dist/migration-executor.js<br/>single IIFE]
    BG --> Package[package-extension.sh]
    Pages --> Package
    Content --> Package
    Preloader --> Package
    Migration --> Package
    Manifest[manifest.json] --> Package
    Package --> Unpacked[.tmp/extension-unpacked]
```

## Why formats differ

- Background is an ES module service worker, so its output stays ESM.
- Extension HTML pages load ESM and may share chunks under `dist/pages/shared/`.
- Content script must be injected as a self-contained IIFE; its config asserts one output file with inline dynamic imports.
- Preloader is an independent small IIFE, separate from the heavier content bundle.
- Legacy migration executor is packaged as its own IIFE so migration logic does not enlarge the Background target.

The Manifest points Chrome at the built service worker and page assets. A source import can therefore be valid JavaScript but still be invalid architecture if it crosses a forbidden bundle boundary; inspect the boundary contract before moving shared code.

## Common commands

| Command | Result |
| --- | --- |
| `npm run dev` | Watch all Rollup targets |
| `npm run build:prod` | Production build for all configured targets |
| `npm run build:content` | Content target only |
| `npm run ext` | Production build plus unpacked package |
| `npm run package:local-unpacked` | Package current build into `.tmp/extension-unpacked` |

After packaging, load `.tmp/extension-unpacked` from `chrome://extensions/` with Developer mode enabled. Build / package checks also validate message and extension package surfaces in CI.

## Source

- [package scripts](https://github.com/cowcfj/save-to-notion/blob/main/package.json) · [Manifest](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json)
- [All-target config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/all.config.mjs)
- [Background config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/background.config.mjs) · [Pages config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/pages.config.mjs)
- [Content config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/content.config.mjs) · [Preloader config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/preloader.config.mjs)
- [Migration config](https://github.com/cowcfj/save-to-notion/blob/main/rollup/migration.config.mjs) · [Package script](https://github.com/cowcfj/save-to-notion/blob/main/tools/package-extension.sh)
