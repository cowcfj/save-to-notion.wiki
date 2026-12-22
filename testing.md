# 測試與 CI

## 測試模型

Vitest 是 unit、contract、integration 和 native ESM regression 的正式 runner；Playwright Chromium project 驗證 extension 的瀏覽器工作流。測試分層和 project routing 由 `vitest.config.mjs` 管理，不要為了某個 test 檔單獨發明 runtime project。

```mermaid
flowchart LR
    Change[Changed source] --> Quick[npm run test:quick]
    Change --> Owner[Owner unit / integration suites]
    Owner --> Contract[Relevant contract tests]
    CI[PR correctness lane] --> Changed[Vitest changed selection]
    CI --> Bundle[Build + package boundary checks]
    Heavy[Coverage gate] --> V8[Full Vitest V8 coverage]
    V8 --> Lines[native ESM line-hit assertion]
    Browser[Playwright E2E] --> Chromium[Production build + Chromium]
```

## 常用命令

| 命令 | 驗證範圍 |
| --- | --- |
| `npm test` | 完整 Vitest suite |
| `npm run test:quick` | 依變更選取相關 Vitest tests |
| `npm run test:coverage` | 完整 V8 coverage 加 native ESM line-hit assertion |
| `npm run test:e2e` | production build 後執行 Chromium E2E |
| `npm run lint` | ESLint |
| `npm run format:check` | Prettier check |

## CI 的分工

PR correctness workflow 使用 changed-test selection；完整 V8 coverage 是獨立 coverage gate。需要高成本 coverage 工作的 PR 會出現 `manual-heavy-gate`，需依 workflow 的 approval 條件處理。CI 還會檢查 production build、message boundary、package surface 和 size gates。一次 `test:quick` 綠燈不代表 full coverage、package 或 E2E 已通過。

## 改動時的選擇

- 先執行該 module 的 owner suite；變動共用 action、storage、bundle 或 CI contract 時，再跑對應 contract suite。
- 改 Vitest selector 或 workflow routing 時，同步檢查 runner / CI contract tests。
- 改 coverage source set、threshold 或 native ESM line-hit 規則時，執行 `npm run test:coverage`。
- 改 UI / tab injection / browser lifecycle 時，按風險補 Playwright E2E，而非只看 jsdom unit tests。

## Source

- [package scripts](https://github.com/cowcfj/save-to-notion/blob/main/package.json) · [Vitest config](https://github.com/cowcfj/save-to-notion/blob/main/vitest.config.mjs)
- [CI workflow](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/ci.yml) · [Coverage gate](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/coverage-gate.yml)
- [Test suite tree](https://github.com/cowcfj/save-to-notion/tree/main/tests)
