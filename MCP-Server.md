# MCP Server

agentic-rss-parser ships a Model Context Protocol (MCP) server that exposes feed parsing, database querying, and article fetching capabilities as tools and resources to any MCP-compatible host (Claude Desktop, Cursor, Cline, custom orchestrators, etc.).

## Starting the server

```bash
# Global install
npm install -g agentic-rss-parser
agentic-rss-mcp

# Local install (from consumer project)
npx agentic-rss-mcp

# Direct from repo clone
pnpm mcp
```

The server communicates over **stdio** using the JSON-RPC 2.0 MCP protocol (version `2024-11-05`).

## Claude Desktop configuration

Add to `~/.config/claude/claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "agentic-rss": {
      "command": "npx",
      "args": ["agentic-rss-mcp"],
      "env": {
        "AGENTIC_RSS_MAX_CONCURRENCY": "3"
      }
    }
  }
}
```

---

## Available Tools

### 1. `fetch_rss_feed`

Fetch and agentically analyse an RSS, Atom, or JSON feed.

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `url` | `string` | required | RSS, Atom, or JSON feed URL |
| `limit` | `number` | `10` | Max items to return (1–1000) |
| `provider` | `'heuristic'\|'openai'\|'anthropic'\|'local'` | `'heuristic'` | Analysis backend |
| `apiKey` | `string` | — | API key for `openai`/`anthropic`. Falls back to environment variables when using standard endpoints. |
| `model` | `string` | provider default | Override the model ID for the selected provider |
| `baseURL` | `string` | — | Override the provider's API base URL (custom endpoints require explicit `apiKey`) |

**Returns:** JSON object `{ results, feedErrors }` where `results` is `Array<{ item, analysis }>`.

---

### 2. `fetch_full_article`

Fetch the full plain-text content of an article URL with HTML stripped.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `url` | `string` | Article URL to fetch |

**Returns:** `{ url, text }` — the URL and plain-text body.

---

### 3. `search_feed_history`

Search previously analyzed articles and intelligence in the persistent database.

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `query` | `string` | required | Keyword query to search across titles, summaries, impact, and tags |
| `limit` | `number` | `20` | Max results to return |

**Returns:** `{ query, results }`

---

### 4. `get_feed_statistics`

Retrieve metrics about processed feeds, total analyses, and relevance ratios.

**Returns:** `{ totalProcessed, totalAnalyses, relevantCount, ignoreCount, feedsCount }`

---

### 5. `prune_database`

Prune cached feed items and analyses older than a specified number of days.

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ttlDays` | `number` | `30` | Number of days of data to retain |

**Returns:** `{ ttlDays, deletedItems, deletedAnalyses }`

---

## Available Resources

### `rss://analyses/latest`

Read the latest relevant article analyses stored in the SQLite database formatted as JSON.

---

## Security & Credential Isolation

- **Custom `baseURL` Isolation:** Environment API keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) are only used for official endpoints (`api.openai.com`, `api.anthropic.com`). If a custom `baseURL` is specified in tool parameters, `apiKey` must be explicitly passed in arguments to prevent credential leakage.
- **SSRF Validation:** All feed URLs and custom `baseURL` endpoints are validated against IANA private/reserved IP blocklists.