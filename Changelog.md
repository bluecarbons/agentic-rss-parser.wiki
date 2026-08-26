# Changelog

All notable changes are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/).

---

## [1.7.3] — 2026-08-26

### Configuration & Supply Chain
- **Added Root `socket.yml` v2 Configuration** — Added official repository-level `socket.yml` adhering to Socket.dev v2 spec with `projectIgnorePaths` for test and example fixtures.

## [1.7.2] — 2026-08-26

### Added & Optimized
- **First-Class Subpath Exports & Zero-Cost Tree-Shaking** — Added dedicated subpath entry points (`agentic-rss-parser/core`, `/json`, `/opml`, `/agent`, `/storage`, `/watcher`, `/mcp`) paired with granular TypeScript `.d.ts` declaration maps.
- **Edge & Serverless Runtime Readiness** — The core XML, Atom, OPML, and JSON Feed parsers can now be imported independently without loading Node.js native bindings (`node:sqlite`, `node:fs`), providing zero-dependency execution in Cloudflare Workers, Next.js Edge, Bun, Deno, and Browser environments.
- **Safe MCP Server Stdio Initialization** — Encapsulated the stdio `readline` interface inside `startServer()`, ensuring importing MCP tool and resource definitions does not attach dangling background event loop listeners.

## [1.7.1] — 2026-08-25

### Security & Supply Chain Hardening
- **Eliminated `createRequire` Dynamic Require** — Switched to native ESM `import { DatabaseSync } from 'node:sqlite'` to eliminate `dynamicRequire` and obfuscated import heuristics flagged by Socket.dev.
- **Added Community Health & Compliance Manifests** — Added `CODE_OF_CONDUCT.md` (Contributor Covenant v2.1) and `CONTRIBUTING.md` to resolve packaging manifest mismatches.
- **Enhanced Module Purity & Tree-Shaking** — Added `"sideEffects": false` to declare side-effect-free package loading.
- **Socket.dev Configuration & Exemption Rules** — Explicitly declared and documented audited runtime networking and filesystem access across all supply chain dimensions.

## [1.7.0] — 2026-08-23

### Security
- **MCP BaseURL Credential Exfiltration Guard** — Environment API keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) are no longer forwarded when a custom `baseURL` is specified in MCP tool calls. Custom proxy endpoints now require explicit `apiKey`.
- **Prototype Pollution & Method Shadowing Fix** — `toJsObject()` uses `Object.hasOwn(res, name)` to prevent collisions with `Object.prototype` methods (`toString`, `valueOf`) and sanitizes reserved object keys (`__proto__`, `constructor`, `prototype`).
- **XML Entity Decoding DoS Prevention** — Added bounds checking (`0 <= codePoint <= 0x10FFFF`) before calling `String.fromCodePoint()` in `unescapeEntities()`.
- **XML Nesting Depth Guard** — Enforced `MAX_XML_DEPTH = 128` cap in `parseXml()` to reject deeply nested XML bombs.
- **SSRF CIDR Blocklist Hardening** — Blocked all remaining IANA reserved ranges, including multicast (`224.0.0.0/4`), reserved Class E (`240.0.0.0/4`), documentation (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`), benchmarking (`198.18.0.0/15`), 6to4 (`2002::/16`), and discard (`100::/64`) prefixes.

### Added
- **JSON Feed (v1 & v1.1) Support** — Native detection and parsing for JSON Feed specification alongside RSS and Atom (`isJsonFeed`, `parseJsonFeed`).
- **Podcast & Media RSS Enclosure Normalization** — Extracted `<enclosure>` audio/video metadata, `<media:thumbnail>`/`<media:content>`, and iTunes podcast tags (`itunes:duration`, `itunes:episode`, `itunes:author`, `itunes:image`).
- **Persistent HTTP Caching (ETag / Last-Modified)** — Added `feed_cache` table to SQLite and memory storage. Automatic conditional GET handling with HTTP 304 Not Modified.
- **Database Search & Analytics APIs** — Added `storage.searchAnalyses(query, opts)` for keyword searches across stored articles, and `storage.getStatistics()` for database metrics.
- **Custom Prompts & Prompt Templates** — `createAnalyzer()` now accepts `systemPrompt` and `promptTemplate` for domain-specific evaluation workflows.
- **Expanded MCP Server Tools & Resources** — Added `search_feed_history`, `get_feed_statistics`, and `prune_database` tools, plus the `rss://analyses/latest` MCP resource endpoint.

## [1.6.1] — 2026-07-30

### Fixed
- `package.json` — added `urlStrings: true` to the `socket.ignore` block to suppress false-positive static-analysis alerts on Socket.dev given the package's zero-dependency, intentionally networked design
- `README.md` — release banner updated to v1.6.1

## [1.6.0] — 2026-07-30

### Added
- `parseOpml(xmlString)` — zero-dependency OPML Outline XML parser, returning structured feed lists with categories and URLs
- `createFeedWatcher(config)` — continuous background polling `EventEmitter` with automatic conditional-GET headers and `result` / `poll` / `feedError` / `error` / `stop` events
- `storage.exportForEmbedding(opts?)` on both `createStorage` and `createMemoryStorage` — formats stored analyses into vector-database-ready `{ text, metadata }` documents
- `runAgenticParser`'s `parserOptions` now accepts a dynamic resolver function `(feedUrl) => ParserOptions`, enabling custom per-feed User-Agents and headers

## [1.5.0] — 2026-07-19

### Security
- **DNS-rebinding gap closed** — `assertHttpUrl()` previously only inspected the literal hostname string. Added `assertResolvedHostSafe()`, an async DNS-aware check run before the initial request and after every redirect hop, rejecting the request if any resolved address is private, loopback, link-local, or carrier-grade-NAT
- **Missing IPv6 link-local range** — the private-address check now covers `fe80::/10` and IPv4-mapped IPv6 literals (`::ffff:a.b.c.d`)
- **True streaming size caps** — the 5 MB feed / 1 MB LLM-response caps previously relied on `content-length` (absent on chunked responses, or forgeable) and only checked *after* the full body had buffered. Replaced with `readBodyWithCap()`, which counts bytes incrementally and aborts the connection the instant the cap is exceeded

### Fixed
- Unquoted-attribute regex no longer truncates values containing `/` — this broke the most common unquoted attribute in the wild, a URL (`<link href=http://example.com/feed>`)
- MCP server's `fetch_rss_feed` `provider` argument previously had no way to receive credentials — added `apiKey` / `model` / `baseURL` tool arguments with environment-variable fallback
- CLI gained `--provider`, `--api-key`, `--model`, and `--base-url` flags — previously the CLI had no way to select an LLM provider at all
- Fixed a `maxItems` race across concurrently-processed feeds that could let the total slightly exceed the configured cap
- Removed a stale "Built on fast-xml-parser" reference in `package.json` — the package has zero runtime dependencies and always used a hand-rolled parser

## [v1.4.1] — 2026-07-06 

### Enhancement 
- Security & cohesion audit: createRequire replaces bare require() in storage.js (ESM correctness), cli.js now imports DEFAULT_DB_PATH from the shared core/db-path.js module, CLI usage message corrected to agentic-rss binary name.

## [1.4.0] — 2026-07-03

### Added
- `runAgenticParser` now accepts `config.maxItems` — stops processing after N items are stored, fixing the MCP `limit` dedup bug (#7)
- `parseFeed()` now surfaces `feedErrors` via `console.warn` and `results.feedErrors` (#6)
- MCP server in-process semaphore (`enqueueToolCall`) with `AGENTIC_RSS_MAX_CONCURRENCY` env var support, default concurrency 3 (#8)
- `createMemoryStorage().markProcessed()` now honours `item.processedAt` for backfill / migration / deterministic tests
- New `src/core/db-path.js` module — single source of truth for `DEFAULT_DB_PATH` resolution (#9)
- `attrRegex` in `parseXml` extended to handle unquoted attribute values and boolean flag attributes (#10)
- `src/tools.js` now re-exports everything from `src/index.js` — no longer a partial stub (#11)
- `src/core/db-path.js` added to lint script

### Fixed
- Flaky `pruneOlderThan` test replaced with deterministic `processedAt` backdate pattern
- Three `pruneOlderThan` boundary tests added (old only, recent only, mixed)
- `stripHtml` JSDoc rewritten to document both removal passes and `<form>` block removal

---

## [1.3.6] — prior

### Added
- `createMemoryStorage()` — pluggable in-memory `StorageAdapter` for Node 18/20 and tests (#4)
- Iterator-based `mapWithConcurrency` replacing shared-index pattern (#5)
- 26-test adversarial XML and `stripHtml` test suite (#3)
- `config.storage` parameter on `runAgenticParser` — supply your own `StorageAdapter`
- `feedErrors` returned from `runAgenticParser` (was silent before)
- Stable SHA-256 item IDs (was `crypto.randomUUID()` fallback — defeated deduplication)
- `ParserCompat.parseFile()` for local filesystem XML
- Heuristic confidence polarity fix — `ignore` items now scale confidence downward
- Prompt injection mitigation in `provider.js` (`sanitizeForPrompt`, control-char stripping)
- LLM response body size cap (1 MB)
- `assertHttpUrl()` in `core/http.js` — rejects non-HTTP URLs before network calls
- MCP server `provider` allowlist security guard
- `DEFAULT_DB_PATH` two-tier resolution strategy

### Fixed
- `contentSnippet` double-assignment clobbering in `normalizeItem`
- `isoDate` raw string passthrough replaced with `safeIsoDate()` (ISO 8601 or null)
- `fetchFullArticle` fetch trigger: `item.contentSnippet?.trim()` check instead of falsy check
- Empty `choices` / `content` array guards for OpenAI and Anthropic responses
- Anthropic JSON parse wrapped in try/catch with descriptive error