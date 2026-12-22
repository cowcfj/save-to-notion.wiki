# 貢獻與發布

## 提交 Pull Request

1. 先閱讀 repo 的 [Pull Request template](https://github.com/cowcfj/save-to-notion/blob/main/.github/pull_request_template.md) 和相關開發文件。
2. 依變更範圍執行測試與品質檢查；測試入口見[測試與 CI](testing)。
3. 使用符合 Conventional Commits 的 PR title，並在描述中交代變更、驗證及相關 Issue。
4. 如修改 scripts、pages、tests、Vitest config、CI workflow 或 package manifests，遵循 PR template 的 `manual-heavy-gate` 與完整 coverage 要求。

## 發布

版本與 release notes 由 `release-please` workflow 管理。不要手動建立或推送 release tag；發布細節以 workflow 和 repo policy 為準。

## 社群規範

所有參與者均受 [Code of Conduct](https://github.com/cowcfj/save-to-notion/blob/main/CODE_OF_CONDUCT.md) 約束。回報問題時請提供重現步驟、相關環境資訊及必要的診斷資料；提交前先移除憑證、token 和其他敏感資料。

## 來源

- [Pull Request template](https://github.com/cowcfj/save-to-notion/blob/main/.github/pull_request_template.md)
- [release-please workflow](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/release-please.yml)
- [CODE_OF_CONDUCT.md](https://github.com/cowcfj/save-to-notion/blob/main/CODE_OF_CONDUCT.md)
- [README.md](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
