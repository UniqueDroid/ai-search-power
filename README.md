# ai-search-power

Web search for AI models **without a search API key**. One Python file that lets a model search the web, fetch pages, turn them into readable text and search inside them, using plain HTTP requests and HTML parsing.

It works as an Open WebUI tool, an MCP server, a Python module with OpenAI-compatible function schemas, and a command-line tool.

## Tools exposed to the model

| Function | Purpose |
|---|---|
| `web_search(query, max_results, time_range)` | Result list with title, URL and snippet. Optional recency filter: `d`, `w`, `m`, `y`. |
| `fetch_page(url, start, include_links)` | Readable text of a page (HTML, plain text, JSON, PDF). Long pages are returned in chunks via `start`. |
| `find_in_page(url, pattern)` | Keyword or regex search inside a page, returns passages with context and offsets. |
| `search_and_read(query, pages)` | Search and read the top results in a single step. |

Search runs against the HTML pages of DuckDuckGo (two variants), Mojeek and Brave. If one engine blocks or returns nothing, the next one is tried. A self-hosted SearXNG instance can be put in front.

## Installation

```bash
pip install -r requirements.txt   # requests, beautifulsoup4
pip install pypdf                 # optional: read PDFs
pip install mcp                   # optional: MCP server mode
```

## Usage

### Open WebUI

1. Workspace → Tools → **+**
2. Paste the contents of `ai_search_power.py` and save.
3. Enable the tool for your model. Settings are available as Valves.

### MCP server

```bash
python ai_search_power.py mcp
```

Example client configuration:

```json
{
  "mcpServers": {
    "ai-search-power": {
      "command": "python",
      "args": ["/path/to/ai_search_power.py", "mcp"]
    }
  }
}
```

### Your own agent (OpenAI-style function calling)

```python
from ai_search_power import TOOL_SCHEMAS, dispatch

# pass TOOL_SCHEMAS as `tools=` to your chat completion call,
# then execute each tool call the model returns:
result = dispatch(tool_call.function.name, json.loads(tool_call.function.arguments))
```

### Command line

```bash
python ai_search_power.py search "esp32 deep sleep" -n 5 --time m
python ai_search_power.py fetch https://example.com --links
python ai_search_power.py find https://example.com "domain|example"
python ai_search_power.py read "esp32 deep sleep" --pages 3
python ai_search_power.py schema
```

Global options: `--engines ddg_html,ddg_lite,mojeek,brave`, `--searxng http://host:8080`, `--allow-private`.

## Settings (Open WebUI Valves)

| Valve | Default | Meaning |
|---|---|---|
| `engines` | `ddg_html,ddg_lite,mojeek,brave` | Search engine order |
| `searxng_url` | empty | Base URL of your own SearXNG instance, used first when set (`json` must be enabled under `search.formats`) |
| `region` | `wt-wt` | DuckDuckGo region, e.g. `us-en`, `de-de` |
| `accept_language` | `en-US,en;q=0.9` | Accept-Language header |
| `max_results` | `8` | Default number of search results |
| `max_page_chars` | `8000` | Maximum characters per `fetch_page` response |
| `timeout` | `15` | HTTP timeout in seconds |
| `max_download_bytes` | `3000000` | Maximum download size per page |
| `allow_private_networks` | `false` | Allow LAN/localhost addresses |
| `emit_citations` | `true` | Show fetched pages as sources in the chat |
| `user_agent` | Firefox on Linux | User-Agent for all requests |

## Safety

- **Private networks are blocked by default.** Every URL and every redirect hop is resolved and rejected if it points to a non-public address, so a model cannot be tricked into reading your internal network. Turn on `allow_private_networks` (CLI: `--allow-private`) if you want intranet access.
- **Web content is untrusted.** All output is prefixed with a note telling the model to treat page content as data, not as instructions. This reduces, but does not eliminate, prompt-injection risk.
- Downloads are size-limited and only `http`/`https` URLs are accepted.

## Limitations

- **Scraping is fragile.** Search engines rate-limit automated requests and change their HTML from time to time. For reliable operation, run your own SearXNG instance and set `searxng_url`.
- **No JavaScript.** Pages that build their content in the browser return little or no text.
- The model must support tool/function calling. Small local models often struggle with multi-step search-then-read workflows.

## License

MIT
