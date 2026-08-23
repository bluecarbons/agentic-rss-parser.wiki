# API Reference

All exports are available from the main entry point:

```js
import { ... } from 'agentic-rss-parser';
```

---

## `createParser(options?)`

Returns a `ParserCompat` instance — drop-in replacement for `rss-parser`.

```ts
createParser(options?: ParserOptions): Parser
```

**`ParserOptions`**

| Field | Type | Default | Description |
|---|---|---|---|
| `normalize` | `boolean` | `true` | Normalize field names |
| `customFields.feed` | `Array` | `[]` | Extra feed-level fields to extract |
| `customFields.item` | `Array` | `[]` | Extra item-level fields to extract |
| `headers` | `Record<string,string>` | — | Extra HTTP request headers |
| `timeout` | `number` | `10000` | HTTP timeout in ms |
| `maxRedirects` | `number` | `5` | Max HTTP redirects to follow |

---

## `Parser` instance methods

### `parser.parseFeed(urls, config?)`

Full agentic pipeline — fetch, parse, deduplicate, HTTP conditional caching, analyse.

```ts
parseFeed(urls: string | string[], config?: ParseFeedConfig): Promise<FeedResultsArray>
```

**`ParseFeedConfig`**

| Field | Type | Default | Description |
|---|---|---|---|
| `dbPath` | `string` | `cwd/data/rss-agent.db` | SQLite DB path |
| `storage` | `StorageAdapter` | — | Custom adapter (overrides `dbPath`) |
| `fetchFullArticle` | `boolean` | `false` | Fetch + strip full article HTML |
| `concurrency` | `number` | `1` | Max parallel feed fetches (max 16) |
| `maxItems` | `number` | — | Stop after N items are stored |
| `analyzer` | `Function` | — | Custom analyzer `({ item, context }) => AnalysisResult` |
| `model` | `AnalyzerConfig` | — | Provider config for built-in LLM adapters |

**Returns** `FeedResultsArray` — an `Array<{ item, analysis }>` with an extra `.feedErrors` property.

### `parser.parseURL(url, callback?)`
Fetch a URL and return a raw parsed feed object (no analysis). Supports RSS, Atom, and JSON Feed. Supports callback style.

### `parser.parseString(xml, callback?)`
Parse raw RSS/Atom XML or JSON Feed string into a normalized feed object. Synchronous internally.

### `parser.parseFile(path, callback?)`
Read a local file and parse as feed XML.

---

## `parseFeedXml(xml, options?)` / `parseFeedString(xml, options?)`

Synchronously parse a raw RSS 2.0, Atom, or JSON Feed string into a normalized feed object.

```ts
parseFeedXml(xml: string, options?: ParserOptions): ParserFeed
```

Extracts:
- Core fields: `title`, `link`, `pubDate`, `isoDate`, `guid`, `content`, `contentSnippet`, `creator`, `categories`
- Enclosures: `enclosure: { url, type, length }`
- Media RSS: `media: { thumbnail, medium }`
- iTunes Podcast tags: `itunes: { duration, episode, author, image, summary }`

---

## `isJsonFeed(content)` & `parseJsonFeed(input, options?)`

Detect and parse JSON Feed v1 and v1.1 feeds (`https://jsonfeed.org/version/1.1`).

```ts
isJsonFeed(content: string | object): boolean
parseJsonFeed(input: string | object, options?: ParserOptions): ParserFeed
```

---

## `runAgenticParser(config)`

Low-level pipeline. Returns `{ results, feedErrors }` directly. Automatically sends conditional GET (`ETag` / `If-Modified-Since`) headers when storage is provided.

```ts
runAgenticParser(config: AgenticParserConfig): Promise<AgenticParserResult>
```

**`AgenticParserConfig`**

| Field | Type | Required | Description |
|---|---|---|---|
| `feedUrls` | `string[]` | ✅ | Feed URLs to process |
| `dbPath` | `string` | ✅ (or `storage`) | SQLite DB path |
| `storage` | `StorageAdapter` | — | Custom adapter (overrides `dbPath`) |
| `fetchFullArticle` | `boolean` | — | Fetch full article body |
| `concurrency` | `number` | — | Max parallel feed fetches |
| `maxItems` | `number` | — | Stop after N items stored |
| `parserOptions` | `ParserOptions` | — | Options forwarded to XML parser |
| `analyzer` | `Function` | — | Custom analyzer function |
| `model` | `AnalyzerConfig` | — | Built-in provider config |

---

## `createAnalyzer(config?)`

Build an analyzer function for use in `runAgenticParser({ analyzer })`.

```ts
createAnalyzer(config?: AnalyzerConfig): Promise<AnalyzerFn>
```

**`AnalyzerConfig`**

| Field | Type | Default | Description |
|---|---|---|---|
| `provider` | `'heuristic'\|'openai'\|'anthropic'\|'local'` | `'heuristic'` | Analysis backend |
| `model` | `string` | provider default | Model ID string |
| `apiKey` | `string` | — | API key (required for openai/anthropic) |
| `baseURL` | `string` | — | Override endpoint URL |
| `systemPrompt` | `string` | — | Custom system prompt for evaluation |
| `promptTemplate` | `string \| Function` | — | Custom user prompt template with placeholders (`{{title}}`, `{{snippet}}`, `{{context}}`) |
| `signals` | `string[]` | — | Replace default heuristic signals |
| `extraSignals` | `string[]` | — | Append to default signals |
| `threshold` | `number` | `3` | Min signal matches to mark relevant |

---

## `createFeedWatcher(config)`

Create a continuous background polling `EventEmitter` — call `.start()` to begin, `.stop()` to end, `.pollNow()` to trigger an out-of-band poll immediately.

```ts
createFeedWatcher(config: WatcherConfig): FeedWatcher
```

**Events:** `result`, `poll`, `feedError`, `error`, `stop`.

---

## `parseOpml(xml)`

Parse an OPML subscription-list XML string into structured feed outlines, including nested folder/category outlines.

```ts
parseOpml(xml: string): OpmlResult
```

---

## `createStorage(dbPath)` & `createMemoryStorage()`

Create a SQLite or in-memory `StorageAdapter`.

### `storage.getAnalyses(opts?)`
Query stored analyses filtered by feed or decision with pagination (`limit`, `offset`).

### `storage.searchAnalyses(query, opts?)`
Search across titles, summaries, impact statements, and tags.

```ts
storage.searchAnalyses(query: string, opts?: { limit?: number }): StorageAnalysisRow[]
```

### `storage.getStatistics()`
Retrieve metrics on stored intelligence:

```ts
storage.getStatistics(): {
  totalProcessed: number;
  totalAnalyses: number;
  relevantCount: number;
  ignoreCount: number;
  feedsCount: number;
}
```

### `storage.pruneOlderThan(ttlDays)`
Prune records older than TTL days.

### `storage.exportForEmbedding(opts?)`
Format stored analyses into vector-database-ready documents.

---

## `AnalysisResult` shape

```ts
{
  decision: 'relevant' | 'ignore';
  confidence: number;        // 0–100
  summary: string;
  impact: string;
  actionItems: string[];
  tags: string[];            // matched signals or LLM-assigned tags
}
```