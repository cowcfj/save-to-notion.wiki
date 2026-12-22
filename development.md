# 開發環境

## 需求與安裝

專案 `package.json` 宣告 Node.js `>=20`。取得 repo 後安裝 lockfile 指定的依賴：

```bash
npm ci
```

## 常用命令

```bash
npm run dev           # Rollup watch build
npm run build:prod    # production build
npm run ext           # production build + unpacked extension package
npm test              # full Vitest suite
npm run test:e2e      # production build + Chromium Playwright suite
```

`npm run ext` 產生 `.tmp/extension-unpacked`，可在 `chrome://extensions/` 以開發者模式載入。

## 主要目錄

- `scripts/content/`：頁面擷取、sanitization 與內容轉換。
- `scripts/background/`：Service Worker handlers、Notion/storage services。
- `scripts/highlighter/`：浮動標註工具及其 runtime。
- `pages/`：Popup、Options 和 Side Panel 頁面。
- `tests/`：unit、contract、integration 與 E2E 測試。
- `docs/specs/`：架構、資料流程與系統契約說明。

## 延伸閱讀

- [架構與資料流](architecture)
- [測試與 CI](testing)
- [貢獻與發布](contributing)
- [README 開發說明](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
- [package.json](https://github.com/cowcfj/save-to-notion/blob/main/package.json)
- [Rollup configuration](https://github.com/cowcfj/save-to-notion/tree/main/rollup)
