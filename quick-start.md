# 快速開始

## 安裝

從 [Chrome Web Store](https://chromewebstore.google.com/detail/save-to-notion-smart-clip/gmelegphcncnddlaeogfhododhbcbmhp) 安裝，或從 [GitHub Releases](https://github.com/cowcfj/save-to-notion/releases) 下載發布包，再於 `chrome://extensions/` 載入未封裝擴充功能。

## 連接 Notion

官方發布版本可從擴充功能設定啟動 Notion OAuth。自行建置版本預設不包含官方 OAuth proxy 設定，請使用 Internal Integration Token；建立 integration 後，還要在 Notion 目標頁面的 Connections 中授權該 integration。

## 設定保存目標

在設定頁選擇可存取的 Notion page 或 database/data source 作為保存目標。若清單沒有顯示目標，先確認該目標已分享給 integration。完整授權與 ID 說明請參閱[使用者指南](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)及[Notion 連線與資料](notion-integration)。

## 保存網頁

開啟要保存的頁面，點擊擴充功能圖示並選擇保存動作與目標。成功後可從 popup 的 Notion 開啟連結查看結果。部分動態頁面需先捲動，讓頁面載入內容，再執行保存。

## 標註文字

從 popup 啟動標註後，使用頁面右側 Floating Rail 選擇顏色並標記文字；要將標註同步至 Notion，使用 rail 上的同步動作。

## 來源

- [README.md: 安裝與授權](https://github.com/cowcfj/save-to-notion/blob/main/README.md)
- [USER_GUIDE.md: 快速開始與使用情境](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [設定頁 HTML](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.html)
- [Popup](https://github.com/cowcfj/save-to-notion/blob/main/pages/popup/popup.html)
