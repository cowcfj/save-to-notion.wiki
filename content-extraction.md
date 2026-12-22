# Content Extraction

Content extraction 的目標是把多種網站 DOM 收斂成同一種可轉換的結果，而不是假設每個網站都有一致的 `<article>`。入口 `ContentExtractor` 先嘗試已識別的 Next.js path，再走標準頁面複雜度判斷；標準 path 可在 Markdown-oriented extraction 和 Readability extraction 之間選擇，並保留 fallback。

```mermaid
flowchart TD
    Page[Current page DOM] --> Entry[ContentExtractor]
    Entry --> DetectNext{Next.js data detected?}
    DetectNext -->|yes, resolved| Next[NextJsExtractor]
    DetectNext -->|no / empty / error| Complexity[detectPageComplexity]
    Complexity --> Select[selectExtractor]
    Select --> Markdown[MarkdownExtractor]
    Select --> Readability[ReadabilityAdapter]
    Markdown --> Meta[MetadataExtractor]
    Readability --> Meta
    Next --> Meta
    Meta --> Images[ImageCollector]
    Images --> Convert[ConverterFactory / DomConverter]
    Convert --> Clean[Sanitize and normalize blocks]
    Clean --> Result[Content result: blocks + metadata]
```

## Pipeline responsibilities

1. `ContentExtractor` coordinates strategy selection and catches site-specific extraction failures so a general fallback can run.
2. `ReadabilityAdapter` identifies article-like content and provides quality checks / CMS-oriented fallbacks; `MarkdownExtractor` targets documentation-like pages.
3. `MetadataExtractor` collects title, author, canonical URL and related page metadata. `ImageCollector` selects and validates featured/gallery image candidates.
4. `ConverterFactory` chooses conversion behavior; `DomConverter` turns sanitized DOM into nested Notion blocks and applies supported block cleanup.
5. Content entry returns serializable blocks and metadata to Background; it does not call the Notion API itself.

## Quality and failure behavior

No extractor can recover content the browser has not loaded or cannot access. Empty or malformed framework data should fall through rather than block the entire save. DOM structure, delayed hydration, lazy images and site-specific markup are common causes of partial extraction; debug the selected strategy before changing Notion serialization.

HTML cleanup runs at content-side boundaries because sanitizer dependencies require DOM APIs. See [security](security), [Next.js extraction](nextjs-extraction) and [image pipeline](image-pipeline) for specialized paths.

## Source

- [Content entry](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/index.js) · [ContentExtractor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ContentExtractor.js)
- [Page complexity selection](https://github.com/cowcfj/save-to-notion/blob/main/scripts/utils/pageComplexityDetector.js)
- [ReadabilityAdapter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ReadabilityAdapter.js) · [MarkdownExtractor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/MarkdownExtractor.js)
- [MetadataExtractor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/MetadataExtractor.js) · [ImageCollector](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/ImageCollector.js)
- [ConverterFactory](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/converters/ConverterFactory.js) · [DomConverter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/converters/DomConverter.js)
