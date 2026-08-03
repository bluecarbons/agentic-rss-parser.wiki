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

Full agentic pipeline — fetch, parse, deduplicate, analyse.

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
Fetch a URL and return a raw parsed feed object (no analysis). Supports callback style.

### `parser.parseString(xml, callback?)`
Parse raw XML string into a feed object. Synchronous internally.

### `parser.parseFile(path, callback?)`
Read a local file and parse as feed XML.

---

## `runAgenticParser(config)`

Low-level pipeline. Returns `{ results, feedErrors }` directly.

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

**Returns**
```ts
{
  results: Array<{ item: NormalizedItem, analysis: AnalysisResult }>,
  feedErrors: Array<{ feedUrl: string, error: string }>
}
```

---

## `analyzeFeedItem(item, options?)`

Analyse a single feed item. Used internally but exported for custom pipelines.

```ts
analyzeFeedItem(item, options?: {
  fetchFullArticle?: boolean;
  analyzer?: Function;
  signals?: string[];
  extraSignals?: string[];
  threshold?: number;
}): Promise<AnalysisResult>
```

---

## `heuristicAnalyze(item, context?, options?)`

Synchronous heuristic scorer. No LLM, no async.

```ts
heuristicAnalyze(item, context?: string, options?: {
  signals?: string[];
  extraSignals?: string[];
  threshold?: number;   // default: 3
}): AnalysisResult
```

---

## `createStorage(dbPath)`

Create a SQLite-backed `StorageAdapter`. Requires Node ≥ 22.5.0.

```ts
createStorage(dbPath: string): StorageAdapter
```

---

## `createMemoryStorage()`

Create an in-memory `StorageAdapter`. Data is lost when the process exits. Works on any Node version.

```ts
createMemoryStorage(): StorageAdapter
```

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
| `signals` | `string[]` | — | Replace default heuristic signals |
| `extraSignals` | `string[]` | — | Append to default signals |
| `threshold` | `number` | `3` | Min signal matches to mark relevant |

---

## `createFeedWatcher(config)`

Create a continuous background polling `EventEmitter` — call `.start()` to begin, `.stop()` to end, `.pollNow()` to trigger an out-of-band poll immediately.

```ts
createFeedWatcher(config: {
  feedUrls: string[];
  intervalMs?: number;        // default 60000, floor 1000
  parserOptions?: object | ((feedUrl: string) => object);
  storage?: StorageAdapter;
  dbPath?: string;
  fetchFullArticle?: boolean;
  concurrency?: number;
  model?: AnalyzerConfig;
  analyzer?: Function;
}): FeedWatcher
```

**Events**

| Event | Payload | Fires |
|---|---|---|
| `result` | `{ item, analysis }` | Once per newly ingested item |
| `poll` | `{ results, feedErrors, timestamp }` | After each poll cycle completes |
| `feedError` | `{ feedUrl, error }` | On a per-feed fetch/parse error |
| `error` | `Error` | On an unexpected watcher-level error |
| `stop` | — | When `.stop()` is called |

```js
import { createFeedWatcher } from 'agentic-rss-parser';

const watcher = createFeedWatcher({
  feedUrls: ['https://hnrss.org/frontpage'],
  intervalMs: 5 * 60_000,
  dbPath: './data/rss-agent.db'
});

watcher.on('result', ({ item, analysis }) => {
  if (analysis.decision === 'relevant') console.log(item.title);
});

watcher.start();
// later: watcher.stop();
```

`watcher.isRunning` is a read-only boolean getter reflecting whether polling is active.

---

## `parseOpml(xml)`

Parse an OPML subscription-list XML string into structured feed outlines, including nested folder/category outlines.

```ts
parseOpml(xml: string): {
  title: string;
  feeds: Array<{ title: string; xmlUrl: string; htmlUrl?: string; text?: string; category?: string }>
}
```

```js
import { parseOpml } from 'agentic-rss-parser';
import { readFileSync } from 'node:fs';

const { title, feeds } = parseOpml(readFileSync('./subscriptions.opml', 'utf8'));
for (const feed of feeds) {
  console.log(feed.category, feed.title, feed.xmlUrl);
}
```

---

## Storage adapter read/export methods

Both `createStorage()` and `createMemoryStorage()` return the same `StorageAdapter` shape, which includes read and export methods beyond `hasProcessed` / `markProcessed`:

### `storage.getAnalyses(opts?)`

Query stored analyses joined with their source item.

```ts
getAnalyses(opts?: {
  feedUrl?: string;
  decision?: 'relevant' | 'ignore';
  limit?: number;   // default 50, hard cap 1000
  offset?: number;  // default 0
}): StorageAnalysisRow[]
```

### `storage.pruneOlderThan(ttlDays)`

Delete processed items and analyses older than `ttlDays`. Prevents unbounded growth in long-running deployments (e.g. a `createFeedWatcher` running for months).

```ts
pruneOlderThan(ttlDays: number): { deletedItems: number, deletedAnalyses: number }
```

### `storage.exportForEmbedding(opts?)`

Format stored analyses into vector-database-ready documents — a `text` field summarising the item plus a flat `metadata` object.

```ts
exportForEmbedding(opts?: {
  feedUrl?: string;
  decision?: 'relevant' | 'ignore';  // default 'relevant'
  limit?: number;                    // default 100
}): Array<{
  id: number;
  text: string;       // "Title: ...\nSummary: ...\nImpact: ...\nTags: ..."
  metadata: {
    itemId: string;
    feedUrl: string;
    link: string | null;
    decision: 'relevant' | 'ignore';
    confidence: number;
    publishedAt: string | null;
    createdAt: string;
  };
}>
```

```js
import { createStorage } from 'agentic-rss-parser';

const storage = createStorage('./data/rss-agent.db');
const docs = storage.exportForEmbedding({ limit: 200 });
// docs[i].text / docs[i].metadata are ready to hand to your embedding model
// and vector store of choice (Pinecone, Chroma, pgvector, etc.)
```

---

## `fetchFullArticle(url)`

Fetch a URL and return its plain-text content (HTML stripped).

```ts
fetchFullArticle(url: string): Promise<string>
```

---

## `resolveSignals(options?)`

Resolve the effective signal list given `signals` / `extraSignals` options.

```ts
resolveSignals(options?: { signals?: string[]; extraSignals?: string[] }): string[]
```

---

## `DEFAULT_HEURISTIC_SIGNALS`

The built-in signal array used by the heuristic provider:

```js
['release', 'security', 'vulnerability', 'node', 'javascript', 'typescript',
 'framework', 'api', 'breaking', 'performance', 'agent', 'rss']
```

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