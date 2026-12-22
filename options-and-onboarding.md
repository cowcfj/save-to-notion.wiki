# Options 與 Onboarding

Options is the persistent configuration workspace. First-run onboarding guides authorization and initial destination setup; the full Options page owns later changes to Notion auth, data sources, destination profiles, title format, storage tools, Drive sync and diagnostics.

```mermaid
flowchart TB
    Install[First install] --> Onboarding[Onboarding controller]
    Onboarding --> Auth[Notion OAuth or token setup]
    Auth --> Search[Search available data sources]
    Search --> Destination[Choose initial destination]
    Destination --> Done[Mark onboarding complete]
    Options[Options tabs] --> AuthManager[AuthManager]
    Options --> DataSource[DataSourceManager]
    Options --> Profiles[Destination profile UI]
    Options --> Templates[Title template preview / save]
    Options --> Drive[DriveCloudSyncController]
    Options --> Migration[Migration and storage tools]
```

## Controller boundaries

`options.js` is the page composition and event wiring entry. Feature-specific controllers own auth, destination selection and Drive sync behavior; HTML defines sections and controls. Onboarding logic is split into a controller so step transitions, authorization and data-source selection can be tested without turning the Background into a UI state owner.

The page may display account-gated capabilities, but its visual state is not the authorization source of truth. Requests still pass through domain owners in Background. Be explicit about whether a setting is saved to `chrome.storage.sync`, `chrome.storage.local` or delegated to a profile repository; do not assume every Options tab shares one storage policy.

## Useful task links

- Change Notion authorization: [Authentication and OAuth](authentication-oauth).
- Change target behavior: [Destination profiles](destinations-and-templates).
- Change page-side controls: [Popup](popup-ui) or [Side Panel](sidepanel).
- Change backup/restore: [Drive sync](drive-sync).

## Source

- [Options markup](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.html) · [Options entry](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/options.js)
- [AuthManager](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/AuthManager.js)
- [DataSourceManager](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DataSourceManager.js)
- [Onboarding controller](https://github.com/cowcfj/save-to-notion/blob/main/pages/onboarding/onboardingController.js)
- [Drive controller](https://github.com/cowcfj/save-to-notion/blob/main/pages/options/DriveCloudSyncController.js)
