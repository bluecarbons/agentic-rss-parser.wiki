# CLI

agentic-rss-parser ships two CLI commands:

| Command | Binary | Description |
|---|---|---|
| `agentic-rss` | `bin/agentic-rss.js` | Parse and analyse feeds from the terminal |
| `agentic-rss-mcp` | `bin/agentic-rss-mcp.js` | Start the MCP stdio server |

## `agentic-rss`

```bash
agentic-rss --feed <url> [--feed <url> ...] [options]
```

Feed URLs are passed via repeated `--feed` flags, not as bare positional arguments.

### Options

| Flag | Default | Description |
|---|---|---|
| `--feed <url>` | — | RSS/Atom feed URL. Repeatable — pass `--feed` once per feed. |
| `--db <path>` | `<cwd>/data/rss-agent.db` | SQLite database path for deduplication storage |
| `--fetch-full-article` | off | Fetch and HTML-strip the full article body for each item |
| `--provider <name>` | `heuristic` | Analysis provider: `heuristic`, `openai`, `anthropic`, `local` |
| `--api-key <key>` | — | API key for `openai`/`anthropic`. Falls back to `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` when omitted. |
| `--model <id>` | provider default | Override the model ID for the selected provider |
| `--base-url <url>` | — | Override the provider's API base URL (e.g. a self-hosted Ollama endpoint) |

Only items where `analysis.decision === 'relevant'` are printed to stdout, as pretty-printed JSON. Per-feed fetch/parse errors are written to stderr; the process exits non-zero only if *every* feed failed.

### Examples

```bash
# Basic usage — heuristic analysis (no API key needed)
agentic-rss --feed https://hnrss.org/frontpage

# Multiple feeds, custom DB path
agentic-rss --feed https://hnrss.org/frontpage --feed https://blog.nodejs.org/en/feed --db ./data/my.db

# Fetch full article body alongside each item
agentic-rss --feed https://hnrss.org/frontpage --fetch-full-article

# LLM analysis via Anthropic (api key from flag)
agentic-rss --feed https://hnrss.org/frontpage --provider anthropic --api-key sk-ant-...

# LLM analysis via OpenAI (api key from env)
OPENAI_API_KEY=sk-... agentic-rss --feed https://hnrss.org/frontpage --provider openai --model gpt-4o-mini

# Local Ollama (OpenAI-compatible endpoint)
agentic-rss --feed https://hnrss.org/frontpage --provider local --base-url http://localhost:11434/v1 --model llama3
```

Running `agentic-rss` with no `--feed` flags prints usage and exits with a non-zero status.

## `agentic-rss-mcp`

Starts the JSON-RPC 2.0 MCP server over stdio. See [MCP Server](MCP-Server) for full documentation.

```bash
# Global install
npm install -g agentic-rss-parser
agentic-rss-mcp

# Local install (from consumer project)
npx agentic-rss-mcp

# Direct from repo clone
pnpm mcp

# With concurrency override
AGENTIC_RSS_MAX_CONCURRENCY=5 agentic-rss-mcp
```
