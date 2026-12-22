# 快速開始

## 安裝與啟用

一般使用者可由 [Chrome Web Store](https://chromewebstore.google.com/detail/save-to-notion-smart-clip/gmelegphcncnddlaeogfhododhbcbmhp) 安裝，或在 [GitHub Releases](https://github.com/cowcfj/save-to-notion/releases) 取得官方發布包。自行從 source 建置的步驟見[開發環境](development)和[Build 與 package](build-and-packaging)。

## 連接 Notion 並選擇目標

開啟 Options 完成 onboarding。官方發行 build 提供 Notion OAuth；自行編譯／fork 預設沒有官方 proxy 設定，通常應使用 Internal Integration Token。Token 方式需要把 integration 加入 Notion 目標的 Connections。接著選擇可用的 page 或 data source 作為保存目標。完整邊界見[Authentication 與 OAuth](authentication-oauth)及[保存目標](destinations-and-templates)。

## 保存第一個頁面

1. 開啟希望保存的網頁，等主要內容載入；若有 lazy-loaded 內容，可先捲動頁面。
2. 點擊 extension icon，在 Popup 選擇保存動作及目標。
3. 等待擷取與 Notion request 完成，再用 Popup 提供的 Notion page 入口檢查結果。

保存時，Background 會在 tab 中執行 content bundle，再把結構化 blocks 送交 `NotionService`。頁面本身受登入、付費牆或網站載入狀態影響，擷取結果可能不完整；技術細節見[Content extraction](content-extraction)。

## 標註已保存頁面

在來源頁面選取文字，從 Floating Rail 進入標註狀態並選色。標註可在本機保存，也可同步到對應 Notion page；同步前需先成功保存頁面並保持目前頁面可用。操作與實作詳見[文字標註](highlighting)。

## 進一步閱讀

- [官方使用者指南](https://github.com/cowcfj/save-to-notion/blob/main/USER_GUIDE.md)
- [Popup 操作和狀態](popup-ui)
- [常見問題與排錯](faq)
- [安全與隱私邊界](security)
