# CoinGecko Python SDK

Typed sync and async client for the CoinGecko REST API on Python 3.9+. Published as `coingecko_sdk`.

## Do this first

1. `pip install coingecko_sdk`
2. Set `COINGECKO_PRO_API_KEY` (or `COINGECKO_DEMO_API_KEY`).
3. Run the example below.

## Quick example

```python
import os
from coingecko_sdk import Coingecko

client = Coingecko(
    pro_api_key=os.environ.get("COINGECKO_PRO_API_KEY"),
    environment="pro",  # "demo" for Demo API access (use demo_api_key)
)

price_data = client.simple.price.get(vs_currencies="usd", ids="bitcoin")
print(price_data["bitcoin"].usd)
```

Async: import `AsyncCoingecko` and `await` each call. Faster concurrency: `pip install "coingecko_sdk[aiohttp]"`.

## Requirements

Python 3.9 or higher. Built on `httpx`; responses are Pydantic models (`.to_json()`, `.to_dict()`).

## Learn more

| Topic | Where |
|---|---|
| Every method and type | `api.md` |
| REST API reference | docs.coingecko.com |
| Errors, retries, timeouts, raw responses | `README.md` |
| MCP server for AI assistants | `@coingecko/coingecko-mcp` (see `README.md`) |

## Versioning

The SDK follows SemVer. Rare exceptions ship as minor releases: type-only changes, undocumented internals, changes unlikely to affect users. Releases are automated with release-please; see `CHANGELOG.md` and GitHub Releases. Installed version: `coingecko_sdk.__version__`.

## Issues and contributing

1. Bugs, questions, suggestions: open a GitHub issue on this repo.
2. Security reports: follow `SECURITY.md`.
3. Contributing: read `CONTRIBUTING.md` (`./scripts/bootstrap`, `./scripts/test`, `./scripts/lint`).

Most of the SDK is generated code; edits may conflict with regeneration. `src/coingecko_sdk/lib/` and `examples/` are never overwritten.

## If it breaks

| Symptom | Fix |
|---|---|
| `AuthenticationError` (401) | Check the API key and that `environment` matches it (`pro` / `demo`) |
| `RateLimitError` (429) | Lower request rate; retries already run (`max_retries`) |
| Method missing after upgrade | Print `coingecko_sdk.__version__`; check `CHANGELOG.md` |

---

_This page was generated with AI assistance and reviewed by a human (2026-11-26)._
