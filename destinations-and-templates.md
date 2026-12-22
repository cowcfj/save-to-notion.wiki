# Destination Profiles 與 Title Template

這個頁面包含兩種不同設定：destination profile 決定內容寫入哪個 Notion page / data source；Options 另外提供 title-template 編輯與預覽。它不代表可任意自訂 Notion page body 的 block 模板。依目前公開 `main` 的 save path，title-template 值會被 Options 保存和預覽，但 `saveHandlers` 傳給 `NotionService` 的標題仍是 extraction result 的 `contentResult.title`；目前不能假設這個設定已套用到新建立的 Notion page。

```mermaid
flowchart LR
    Popup[Popup selection] --> Resolver[ProfileResolver]
    Options[Options profile manager] --> Manager[ProfileManager]
    Manager --> Repo[LocalDestinationProfileRepository]
    Repo --> Profiles[Profiles + active / last-used selection]
    Resolver --> Entitlement[Account-gated entitlement]
    Entitlement --> Profile[Resolved destination profile]
    Profile --> Save[Save handler]
    Template[titleTemplate + page metadata] --> Title[Formatted page title]
    Title --> Save
    Save --> Notion[NotionService parent + properties]
```

## Profile model and resolution

`ProfileStore` owns the local repository, default-profile migration and active / last-used selection. `ProfileManager` is the Options-facing management facade; `ProfileResolver` resolves the save target for Background handlers and checks account-based entitlement. The save flow records which destination was used so later actions can refer to the correct Notion page.

Profiles avoid scattering a single hard-coded target across UI surfaces. When changing profile behavior, consider migration from the legacy target, invalid active IDs, entitlement limits and the save handler's resolved destination.

## Title-template setting status

Options stores `titleTemplate` and offers a local preview. Supported preview variables shown by the UI include `{title}`, `{date}`, `{time}`, `{datetime}`, `{url}` and `{domain}`. The current save handler does not read that stored value when building create-page options, so this UI should be treated as a persisted setting / preview surface rather than proof of runtime title transformation. Page body blocks still come from extraction and conversion.

## Source

- [ProfileStore](https://github.com/cowcfj/save-to-notion/blob/main/scripts/destinations/ProfileStore.js)
- [ProfileManager](https://github.com/cowcfj/save-to-notion/blob/main/scripts/destinations/ProfileManager.js) · [ProfileResolver](https://github.com/cowcfj/save-to-notion/blob/main/scripts/destinations/ProfileResolver.js)
- [Save handler profile resolution](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/handlers/saveHandlers.js)
- [Notion page-data builder](https://github.com/cowcfj/save-to-notion/blob/main/scripts/background/services/NotionService.js)
- [Options title template UI](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.html) · [Preview and persistence](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.js)
- [Template storage setting](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/shared/storage.js)
