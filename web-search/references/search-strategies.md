# Search Strategies & Advanced Operators

## Google Search Operators

| Operator | Example | Effect |
|----------|---------|--------|
| `site:` | `site:github.com react hooks` | Limit to domain |
| `filetype:` | `filetype:pdf kubernetes guide` | Filter by file type |
| `intitle:` | `intitle:"getting started" python` | Keyword in page title |
| `inurl:` | `inurl:blog docker compose` | Keyword in URL |
| `-` | `javascript -jquery` | Exclude term |
| `"..."` | `"exact phrase match"` | Exact phrase |
| `*` | `best * for programming` | Wildcard |
| `before:` / `after:` | `ai news after:2026-01-01` | Date range |
| `OR` | `react OR vue tutorial` | Either term |
| `..` | `laptop $500..$1000` | Numeric range |

## Search Strategy

### Broad Research
Start with broad terms, scan top results, then narrow based on what surfaces.

### Specific Lookup
Use exact phrases and operators to zero in. Good for error messages, API names, or specific facts.

### Current Events / News
Add `after:` operator or use the search engine'"'"'s built-in time filter. Click "News" tab on Google for news-specific results.

### Documentation Search
Use `site:` with known doc domains: `site:docs.python.org`, `site:developer.mozilla.org`, `site:learn.microsoft.com`.

## When Results Are Poor

1. **Rephrase**: Try different keywords. If "python async error" gives nothing, try "python asyncio exception handling".
2. **Broaden**: Remove specific qualifiers. Add them back one at a time.
3. **Switch engines**: Different engines index differently. DuckDuckGo for privacy-sensitive topics, Bing for Chinese content, Google for general English.
4. **Follow links**: If the first result page is weak, open a promising result and follow its references.

## Result Evaluation

- Prefer official docs, `.edu`, `.gov`, and well-known project sites (e.g., GitHub repos)
- For technical answers, prefer Stack Overflow answers with high vote counts
- Be skeptical of AI-generated content farms, medium blog spam, and SEO-optimized listicles
- Check dates: prefer content published or updated within the last 2 years for tech topics
