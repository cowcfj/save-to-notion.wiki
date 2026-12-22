# 開發環境

## 先理解執行邊界

這個 repo 同時包含 MV3 Background、extension pages、page-side content bundle、preloader 和 migration executor。開始改動前先看[整體架構](architecture)和[Build targets](build-and-packaging)，確認程式應屬於哪個 runtime。`package.json` 提供目前支援的 Node engine 範圍。

## 安裝依賴

```bash
npm ci
```

## 開發循環

```bash
npm run dev                    # Rollup watch
npm run build:prod             # production bundles
npm run ext                    # production build + unpacked package
npm test                       # complete Vitest suite
npm run test:e2e               # production build + Chromium Playwright
npm run lint
npm run format:check
```

`npm run ext` 會產生 `.tmp/extension-unpacked`，再到 `chrome://extensions/` 開啟 Developer mode 並載入該目錄。開發期間 `npm run dev` 持續重建；重載 unpacked extension 後再驗證 Background 和頁面端行為。

## 按責任找程式碼

- `scripts/content/`：extractor、HTML sanitizer、block converter、image collector。
- `scripts/background/`：message handlers、Notion/storage/injection services。
- `scripts/highlighter/`：Range、HighlightManager、Floating Rail。
- `scripts/destinations/`：destination profile storage、manager、resolver。
- `pages/`：Popup、Options、Onboarding、Side Panel。
- `rollup/`：分 runtime build config 和 bundle boundary plugins。
- `tests/`：unit、contract、integration、native ESM 和 E2E。

## 診斷方式

先跑受影響 owner suite，再依變更邊界選 contract、coverage 或 E2E；不要用 quick selection 代替 full coverage。命令與 CI 行為列於[測試與 CI](testing)。若涉及 extension bundle roots、manifest 或 package script，另外核對[Build 與 package](build-and-packaging)。

## Source

- [package.json](https://github.com/cowcfj/save-to-notion/blob/main/package.json) · [Rollup configs](https://github.com/cowcfj/save-to-notion/tree/main/rollup)
- [Manifest](https://github.com/cowcfj/save-to-notion/blob/main/manifest.json) · [Test config](https://github.com/cowcfj/save-to-notion/blob/main/vitest.config.mjs)
- [Contributing guide](contributing) · [Architecture](architecture)
