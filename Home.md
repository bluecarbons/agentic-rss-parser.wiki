# Agentic-RSS-Parser Wiki

Welcome to the official documentation for **agentic-rss-parser v1.7.3** — an open-source, Node.js RSS/Atom/JSON Feed parser with built-in heuristic and LLM-based relevance analysis, deduplication, HTTP conditional caching, article enrichment, OPML import, a continuous feed watcher, vector-DB export, pluggable storage, a CLI, and an MCP server.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | npm / pnpm install, Node version requirements |
| [Quick Start](Quick-Start) | Working code examples in 5 minutes |
| [Architecture](Architecture) | Module map, data-flow, design decisions |
| [API Reference](API-Reference) | Every exported function and class, with signatures |
| [Configuration](Configuration) | All config knobs — concurrency, providers, signals, custom prompts, timeouts |
| [Storage Adapters](Storage-Adapters) | SQLite adapter, in-memory adapter, ETag caching, search, and custom adapters |
| [MCP Server](MCP-Server) | Running as a Model Context Protocol tool & resource server |
| [CLI](CLI) | `agentic-rss` command-line usage |
| [Testing](Testing) | Running tests, writing new ones, deterministic patterns |
| [Contributing](Contributing) | Branch workflow, PR checklist, sprint conventions |
| [Changelog](Changelog) | Version history |
| [Readme](Readme) | Read Me |

## At a Glance

```bash
npm install agentic-rss-parser
```

```js
import { createParser } from 'agentic-rss-parser';

const parser = createParser();
const results = await parser.parseFeed('https://example.com/feed.xml');

for (const { item, analysis } of results) {
  console.log(analysis.decision, analysis.confidence, item.title);
}
```

No API key required — the default `heuristic` provider works offline.

### What's New in v1.7.0:
- **JSON Feed (v1 & v1.1)** — native parsing alongside RSS and Atom (`isJsonFeed`, `parseJsonFeed`).
- **Podcast & Media Enclosures** — extracts `<enclosure>`, `<media:thumbnail>`, and `itunes:*` metadata.
- **Persistent HTTP Caching** — automatic `ETag` and `Last-Modified` (HTTP 304) reuse in SQLite and memory storage.
- **Database Search & Analytics** — keyword search across stored analyses (`storage.searchAnalyses()`) and database metrics (`storage.getStatistics()`).
- **Custom Prompts** — customizable `systemPrompt` and `promptTemplate` in `createAnalyzer()`.
- **Extended MCP Tools & Resources** — `search_feed_history`, `get_feed_statistics`, `prune_database`, and `rss://analyses/latest`.