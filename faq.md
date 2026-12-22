# 常見問題與排錯

## Notion 連線或保存失敗

- 確認目前 extension build 使用的授權方式可用；自行建置版本預設使用 Internal Integration Token。
- 確認 Notion page/database 已分享給對應 integration，並在設定頁選到正確保存目標。
- 查看 extension 設定頁的診斷工具；匯出 log 前先檢查並移除敏感資訊，再附到 GitHub Issue。

## 擷取內容不完整

先在來源頁面捲動並等待 lazy-loaded content 出現，再重新保存。若仍不完整，回報頁面 URL、操作步驟及預期／實際結果；受登入或付費權限保護、瀏覽器無法讀取的內容不保證可擷取。

## 標註沒有同步

確認頁面仍開啟、Notion 連線有效，並在 Floating Rail 使用同步動作。若網頁狀態不一致，可從設定頁查看頁面資料和標註同步狀態。

## Google Drive 備份提示容量限制

先從設定頁匯出本機備份，再清理不需要的舊資料並重試。Drive 功能目前為測試版；自動備份與手動還原行為不同，詳見[功能概覽](features)與[使用者指南](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)。

## 回報問題

透過 [GitHub Issues](https://github.com/cowcfj/save-to-notion/issues) 回報，提供重現步驟、Chrome／extension 版本及已移除敏感資料的診斷資訊。不要公開 Notion token、OAuth token 或私人頁面內容。

## 來源

- [USER_GUIDE.md: FAQ 與診斷工具](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [Security rules](https://github.com/cowcfj/save-to-notion/blob/main/.agents/.shared/knowledge/security_rules.json)
- [Logger](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/Logger.js)
