# 常見問題與排錯

## 保存請求沒有成功

先確認目前 build 的 Notion auth mode、integration 是否已加入目標 page/data source 的 Connections，以及 Popup 選中的 destination profile。若目標存在但 request 失敗，確認 Notion API 錯誤和 rate-limit 狀態；不要在 Issue 中貼 token 或私人頁面資料。架構可從[Notion integration](notion-integration)和[Notion API](notion-api)追查。

## OAuth 按鈕沒有出現

自行編譯或 fork 的 build 預設沒有官方 OAuth proxy 設定。可使用 Internal Integration Token；若要用 OAuth，需配置自己的 proxy 和 build environment。請參考[Authentication 與 OAuth](authentication-oauth)。

## 擷取內容不完整或圖片缺失

先等待頁面完成 hydration，捲動載入 lazy content，再重新保存。若仍不完整，記錄 URL、預期與實際內容、console / diagnostic error 和重現步驟。受登入、付費牆、瀏覽器限制或頁面未公開到 DOM 的資料無法保證擷取。圖片還取決於 URL 是否可長期由 Notion 讀取。追查[擷取策略](content-extraction)、[Next.js path](nextjs-extraction)或[圖片處理](image-pipeline)。

## 標註出現在頁面，但 Notion 沒更新

頁面內的 CSS Highlight 顯示、本機 storage 寫入和 Notion sync 是不同步驟。確認該 URL 已保存到 Notion、Notion auth 可用，然後在 Floating Rail 明確執行 sync。若本機 annotation 可見但同步失敗，查[highlighting](highlighting)中的 gateway / Notion update path。

## Google Drive 同步提示容量或衝突

Drive sync 為 Beta。自動 sync 只上傳本機 snapshot；restore 是使用者手動操作。容量提示出現時，先匯出本機備份，再清理不需要的舊紀錄。remote snapshot 較新或需人工判斷時，不應強制覆寫。詳見[Drive sync](drive-sync)與[USER_GUIDE](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)。

## 無法注入目前頁面

Chrome internal pages、部分受保護頁面、已關閉 tab 或不支援的 scheme 不允許 content injection。請在一般 `http` / `https` 網頁重試；不要要求使用者擴大 browser permissions 來繞過 Chrome 保護。

## 提交 issue 前

透過 [GitHub Issues](https://github.com/cowcfj/save-to-notion/issues) 提供重現步驟、Chrome / extension version、受影響功能和已清理的診斷資訊。絕不可公開 Notion integration token、OAuth access / refresh token、私人 Notion URL 或頁面內容。

## Source

- [USER_GUIDE FAQ and diagnostics](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [InjectionService errors](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/InjectionService.js)
- [Logger](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/Logger.js)
- [API error sanitizer](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/ApiErrorSanitizer.js)
