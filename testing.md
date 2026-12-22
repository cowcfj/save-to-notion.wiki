# 測試與 CI

## 本地驗證

| 命令                    | 用途                                                         |
| ----------------------- | ------------------------------------------------------------ |
| `npm test`              | 執行完整 Vitest suite                                        |
| `npm run test:quick`    | 依變更選取 Vitest 測試                                       |
| `npm run test:coverage` | 完整 Vitest V8 coverage 與指定 native ESM line-hit assertion |
| `npm run test:e2e`      | production build 後執行 Chromium Playwright suite            |
| `npm run lint`          | ESLint 檢查                                                  |
| `npm run format:check`  | Prettier 格式檢查                                            |

## 測試分層

- `tests/unit/` 驗證模組行為及整合情境。
- `tests/contract/` 驗證 runtime、bundle、package 與 CI 等跨模組契約。
- `tests/e2e/` 使用 Playwright 驗證瀏覽器流程。
- Vitest 使用 `default` 與 `background-vm` project；coverage owner 為 V8 provider。

## CI

PR workflow 會依變更選取相關 Vitest 測試；完整 V8 coverage 是獨立 gate。對指定的高成本變更，合併前亦須依 repo policy 確認 `manual-heavy-gate` approval。不要將一次本地 quick test 解讀為完整 coverage 或 E2E 已通過。

## 來源

- [package.json scripts](https://github.com/cowcfj/save-to-notion/blob/main/package.json)
- [CI workflow](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/ci.yml)
- [Coverage gate](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/coverage-gate.yml)
- [Vitest configuration](https://github.com/cowcfj/save-to-notion/blob/main/vitest.config.mjs)
- [README testing guide](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
