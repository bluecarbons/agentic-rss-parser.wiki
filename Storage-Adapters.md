# Storage Adapters

The `StorageAdapter` interface is duck-typed — any object implementing this interface is accepted by `runAgenticParser({ storage: myAdapter })`.

## Interface

```ts
interface StorageAdapter {
  hasProcessed(id: string): boolean;
  markProcessed(item: {
    id: string; feedUrl: string; title: string;
    link: string; publishedAt?: string | null;
    processedAt?: string;   // ISO 8601 — optional backfill/migration timestamp
  }): void;
  saveAnalysis(itemId: string, analysis: {
    id: string; decision: string; confidence: number;
    summary: string; impact: string;
    actionItems: string[]; tags: string[];
  }): void;
  getFeedCache?(feedUrl: string): { etag: string | null; lastModified: string | null } | null;
  setFeedCache?(feedUrl: string, cacheData: { etag?: string | null; lastModified?: string | null }): void;
  getAnalyses(opts?: GetAnalysesOptions): StorageAnalysisRow[];
  searchAnalyses?(query: string, opts?: { limit?: number }): StorageAnalysisRow[];
  getStatistics?(): { totalProcessed: number; totalAnalyses: number; relevantCount: number; ignoreCount: number; feedsCount: number };
  pruneOlderThan(ttlDays: number): { deletedItems: number; deletedAnalyses: number };
  exportForEmbedding(opts?: { feedUrl?: string; decision?: 'relevant' | 'ignore'; limit?: number }): Array<{
    id: string;
    text: string;
    metadata: Record<string, unknown>;
  }>;
  close(): void;
}
```

---

## `createStorage(dbPath)` — SQLite (Node ≥ 22.5)

Backed by the built-in `node:sqlite` module. Data persists across runs.

```js
import { createStorage } from 'agentic-rss-parser';

const storage = createStorage('/var/lib/myapp/rss.db');
```

The schema is created automatically on first use (`processed_items`, `analyses`, `feed_cache`).

---

## `createMemoryStorage()` — In-memory (any Node version)

Data stored in memory maps. Lost when the process exits. Ideal for:
- Unit and integration tests
- Node 18/20 environments
- Stateless / serverless deployments

```js
import { createMemoryStorage } from 'agentic-rss-parser';

const storage = createMemoryStorage();
```

---

## HTTP Conditional Caching (`getFeedCache` / `setFeedCache`)

Both `createStorage` and `createMemoryStorage` store `ETag` and `Last-Modified` timestamps per feed URL. When `runAgenticParser` polls a feed:
1. It looks up cached headers in storage.
2. It sends `If-None-Match` and `If-Modified-Since`.
3. If the server responds `304 Not Modified`, network payload transfer is avoided and XML/LLM parsing is skipped.

---

## `searchAnalyses(query, opts?)` — Keyword Search

Search stored analyses across titles, summaries, impacts, and tags:

```js
const matches = storage.searchAnalyses('vulnerability', { limit: 10 });
for (const match of matches) {
  console.log(match.title, match.summary);
}
```

---

## `getStatistics()` — Database Metrics

```js
const stats = storage.getStatistics();
// {
//   totalProcessed: 150,
//   totalAnalyses: 150,
//   relevantCount: 35,
//   ignoreCount: 115,
//   feedsCount: 12
// }
```

---

## `exportForEmbedding(opts?)` — Vector DB Export

```js
const docs = storage.exportForEmbedding({
  feedUrl: 'https://example.com/feed',
  decision: 'relevant',
  limit: 100
});
```