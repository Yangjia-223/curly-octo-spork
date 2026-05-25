---
name: web-search
description: Search the web using browser automation and summarize results. Use when Codex needs to search the internet for current information, look up documentation, find answers, research topics, or retrieve any real-time web content that is not available offline. Triggers on requests like "search for X", "look up Y", "find information about Z", "what is the latest on W", or any query requiring live web access.
---

# Web Search

Use browser automation to search the web and return summarized results.

## Choosing the Browser

- **`browser` skill (Codex in-app browser)**: Use for general web searches, public sites, documentation lookups. Best default choice.
- **`chrome` skill (user'"'"'s Chrome)**: Use when search requires logged-in sessions (e.g., authenticated docs, internal tools, services behind login). Also use when the user explicitly asks to use their own Chrome.

## Search Workflow

### 1. Pick a Search Engine

| Engine | URL | Best for |
|--------|-----|----------|
| Google | `https://www.google.com/search?q=<query>` | General search, English content |
| Bing | `https://www.bing.com/search?q=<query>` | General search, Chinese content |
| DuckDuckGo | `https://duckduckgo.com/?q=<query>` | Privacy-focused, no personalization |
| Baidu | `https://www.baidu.com/s?wd=<query>` | Chinese-language content |

Default to Google unless the user prefers a specific engine or the content is Chinese (use Bing or Baidu).

### 2. Navigate and Search

Use the browser skill to navigate to the search URL with the query URL-encoded. Example with Google:

```
browser: open https://www.google.com/search?q=python+async+best+practices
```

### 3. Extract Results

After the page loads, take a screenshot or read the page content. Focus on:
- Top 3-5 organic results (skip ads)
- Featured snippets or knowledge panels
- Titles, URLs, and brief descriptions

### 4. Summarize

Return results to the user as a concise summary:
- Key finding or answer to the query
- 3-5 relevant links with brief descriptions
- Note the source and date if visible

## Follow-up Navigation

To get more detail, navigate into a specific result page, screenshot the relevant content, and summarize. Repeat as needed.

## Search Tips

- **Be specific**: Use precise terms, not vague phrases. `python asyncio gather timeout` beats `how to do async in python`.
- **Site-specific search**: Add `site:domain.com` to limit results. E.g., `site:docs.python.org asyncio gather`.
- **Time-sensitive**: For recent results, use Google'"'"'s Tools -> Any time -> Past week/month. Navigate and click the filter.
- **Multi-hop research**: For complex questions, search broadly first, then dive into specific results for detail.

## References

- For search strategies and advanced operators, see [references/search-strategies.md](references/search-strategies.md).
