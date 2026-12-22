# 貢獻與發布

## 先定位 owner

改動前先辨認執行環境和 domain owner：page DOM 在 content bundle、Notion/storage I/O 在 Background service、UI wiring 在對應 page entry、profile 在 `scripts/destinations/`。如果變更跨 message、storage 或 bundle boundary，要追完 caller、handler、service、contract tests 和 packaging reachability，不要只修表面 UI。

## 提交變更

1. 閱讀 repo 的 [Pull Request template](https://github.com/cowcfj/save-to-notion/blob/main/.github/pull_request_template.md) 並說明行為、風險和驗證結果。
2. 依責任邊界選擇 owner unit / integration suite；跨模組契約再補 contract test。命令見[測試與 CI](testing)。
3. 執行相關 lint、format 和 build/package checks；一次 quick test 不等於全 coverage 或 E2E。
4. 修改 scripts、pages、tests、Vitest config、CI workflow 或 package manifests 時，按 PR template 確認 `manual-heavy-gate` 和 full coverage 要求。
5. 保留最小且可審查的變更，避免順手混入無關格式化或 generated output。

## Release discipline

版本和 release notes 由 `release-please` workflow 管理；不要手動建立或推送 release tag。PR 與 release 以 repo workflow 為準。

## 社群與診斷資料

遵守 [Code of Conduct](https://github.com/cowcfj/save-to-notion/blob/main/CODE_OF_CONDUCT.md)。回報問題時提供重現步驟、Chrome / extension 版本和經過清理的診斷資訊；提交前移除 token、私人 Notion URL、頁面內容與其他敏感資料。

## Source

- [Pull Request template](https://github.com/cowcfj/save-to-notion/blob/main/.github/pull_request_template.md)
- [CI workflow](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/ci.yml) · [Coverage gate](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/coverage-gate.yml)
- [Release Please workflow](https://github.com/cowcfj/save-to-notion/blob/main/.github/workflows/release-please.yml)
- [Code of Conduct](https://github.com/cowcfj/save-to-notion/blob/main/CODE_OF_CONDUCT.md)
