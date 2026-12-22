# Next.js Extraction

Next.js page data can contain a cleaner representation than a hydrated DOM, but its shape varies by router, release and site. `NextJsExtractor` detects candidate data and delegates discovery/selection to `NextJsDataResolver`; extraction can be synchronous or wait for async data and DOM stability before falling back.

```mermaid
flowchart LR
    DOM[Next.js page DOM] --> Detect[NextJsExtractor.detect]
    Detect --> Resolver[NextJsDataResolver]
    Resolver --> Candidates[Embedded JSON / RSC candidates]
    Candidates --> Score[Candidate scoring and content path resolution]
    Score --> Convert[Site block converter]
    Convert --> Result[HTML / blocks + metadata]
    Resolver -->|no viable content| Fallback[Standard extraction]
```

## Resolver and converters

The resolver searches structured payloads and ranks possible article content paths instead of trusting the first object with a familiar key. When a supported site exposes a domain-specific block model, a converter translates those records into content blocks. Current converter modules include BBC, StoryAtoms and Yahoo body blocks. The specialized route still needs a standard extractor fallback because framework metadata is not guaranteed to contain usable article text.

## Debugging a missing article

- Confirm the page is actually Next.js and that its data is present in the current document.
- Check whether the resolver found candidate state and a content path; an embedded payload alone is not proof of an article candidate.
- Separate resolver failure from conversion failure and from later Notion block validation.
- Add representative fixtures for the data shape and a negative/no-state case when changing candidate selection.

## Source

- [NextJsExtractor](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/NextJsExtractor.js)
- [NextJsDataResolver](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/NextJsDataResolver.js)
- [BBC converter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/blocks/BbcBlockConverter.js)
- [StoryAtoms converter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/blocks/StoryAtomsConverter.js)
- [Yahoo body converter](https://github.com/cowcfj/save-to-notion/blob/main/scripts/content/extractors/blocks/YahooBodyBlocksConverter.js)
- [Next.js resolver tests](https://github.com/cowcfj/save-to-notion/tree/main/tests/unit/content/extractors)
