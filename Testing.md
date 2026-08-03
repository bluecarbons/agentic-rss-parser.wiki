# Testing

## Running the test suite

```bash
# Install dependencies first
pnpm install

# Run all tests
pnpm test

# Equivalent
node --test
```

Expected output: **75 passing, 0 failing**.

## Test files

| File | What it tests |
|---|---|
| `test/audit-fixes.test.js` | Security-audit regressions — SSRF/DNS-rebinding, streaming size caps, prompt sanitization |
| `test/compat.test.js` | `ParserCompat` — rss-parser compat API, redirect following, callback style |
| `test/compat-custom-fields.test.js` | `customFields` — feed/item extraction and renaming |
| `test/compat-parity.test.js` | Behavioural parity with the original `rss-parser` API |
| `test/concurrency.test.js` | `mapWithConcurrency` — all items processed exactly once; concurrency=1 and concurrency=8 produce same result set |
| `test/core-parser.test.js` | `parseXml` / `parseFeedXml` / `stripHtml` — CDATA, namespaces, quote-aware `>`, HTML stripping |
| `test/dynamic-options.test.js` | `parserOptions` as a `(feedUrl) => ParserOptions` resolver function |
| `test/export.test.js` | `storage.exportForEmbedding()` — document/metadata shape, filters |
| `test/fixtures.test.js` | Realistic RSS/Atom fixture parsing |
| `test/opml.test.js` | `parseOpml()` — nested categories, malformed input |
| `test/parser.test.js` | `runAgenticParser` — end-to-end pipeline, `feedErrors`, `maxItems` |
| `test/storage-memory.test.js` | `createMemoryStorage` — all interface methods, pagination, pruning boundary cases, independence |
| `test/watcher.test.js` | `createFeedWatcher` — polling, event emission, start/stop/pollNow |

## Writing new tests

Tests use Node's built-in `node:test` runner — no external dependencies.

```js
import test from 'node:test';
import assert from 'node:assert/strict';

test('my new test', () => {
  assert.equal(1 + 1, 2);
});
```

## Deterministic patterns

### ❌ Never rely on wall-clock timing

```js
// BAD — setTimeout races with real time, flaky on slow CI
await new Promise(r => setTimeout(r, 5));
const { deletedItems } = storage.pruneOlderThan(0.000001);
```

### ✅ Use `processedAt` to backdate deterministically

```js
// GOOD — item is unconditionally older than the TTL at any machine speed
const twoDaysAgo = new Date(Date.now() - 2 * 86_400_000).toISOString();
const item = makeItem({ processedAt: twoDaysAgo });
storage.markProcessed(item);  // createMemoryStorage honours processedAt
const { deletedItems } = storage.pruneOlderThan(1);  // 1-day TTL
assert.equal(deletedItems, 1);
```

## Lint check

```bash
pnpm lint
```

This runs `node --check` over all source files (syntax validation, no execution).