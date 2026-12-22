# Image Pipeline

Images are collected as part of extraction, not uploaded by a separate image-hosting service. The pipeline chooses a featured image, scans article/gallery candidates, normalizes URLs, filters invalid or duplicate candidates and emits Notion-compatible external image blocks. Whether Notion can fetch a remote image remains dependent on the source URL.

```mermaid
flowchart TD
    Page[Page metadata + DOM] --> Featured[og:image / twitter:image]
    Page --> Gallery[Article and gallery selectors]
    Featured --> Normalize[Resolve and clean URL]
    Gallery --> Normalize
    Normalize --> Validate{Valid and eligible?}
    Validate -->|duplicate / too small / invalid| Skip[Skip candidate]
    Validate -->|temporary URL| Placeholder[Readable placeholder block]
    Validate -->|accepted| Block[External image block]
    Placeholder --> Dedupe[Deduplicate and order]
    Block --> Dedupe
    Dedupe --> Convert[Notion block conversion]
```

## Selection details

`ImageCollector` prefers social metadata for the featured image and uses DOM selectors as fallback. Gallery candidates are compared against the featured image and one another. Candidate URL cleanup handles relative URLs; URL validators and image configuration provide the policy boundary for supported sources and dimensions. Some temporary / expiring image URLs cannot be depended on later, so the collector substitutes an explanatory content block instead of treating them as durable external images.

Image metadata such as `alt` text and dimensions is carried for downstream decisions. Missing dimensions do not automatically mean a candidate is invalid; known undersized images can be filtered. Avoid documenting selector lists or numeric thresholds as stable user contracts because they are implementation configuration.

## Source

- [ImageCollector](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ImageCollector.js)
- [Image URL utilities](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/imageUtils.js)
- [Temporary image placeholder](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/temporaryImagePlaceholder.js)
- [Shared content configuration](https://github.com/cowcfj/save-to-notion/blob/main/scripts/config/shared/content.js)
- [Image collector tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/unit/content/extractors)
