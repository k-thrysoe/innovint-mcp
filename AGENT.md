# AGENT.md - MCP Adapter for InnoVint (Python Setup)

## Goal

Build a Python MCP server adapter that can query and optionally mutate InnoVint
data by calling the API host (for example `https://sutter.innovint.us/...`)
using the same Bearer token the SPA uses, without vendor OAuth client
registration.

Approach:
- Acquire/refresh auth by automating official web login via Playwright.
- Extract and cache short-lived JWT access token from browser network traffic.
- Use a pure HTTP client for API calls with `Authorization: Bearer <token>`.
- Re-auth on token expiry or `401/403` using single-flight refresh protection.

## Constraints

- No OAuth client registration (vendor-only).
- Do not rely on undocumented private auth endpoints.
- Avoid scraping DOM for business data; use API after authentication.
- Never log or persist plaintext tokens.

## Observed API/Auth Shape

- SPA origin: `https://cellar.innovint.us`
- API host: `https://sutter.innovint.us`
- API auth: `Authorization: Bearer <JWT>`
- JWT issuer: `https://auth.innovint.us` (OIDC-style, short-lived `exp`)

Implication: stateless bearer token is sufficient once acquired.

## Architecture

1. Auth Broker (`playwright`)
- Owns login automation.
- Handles MFA/SSO interactively as needed.
- Intercepts outbound API requests to extract bearer token.
- Optionally persists encrypted `storage_state`.

2. Token Cache
- Stores `{access_token, exp, obtained_at}` per profile.
- Treats token as stale at `<60s` remaining.
- Uses single-flight locking for refresh.

3. API Client (`httpx`)
- Calls `https://sutter.innovint.us`.
- Injects bearer token header.
- Retries once after `401/403` after refresh.

4. MCP Server
- Exposes tools.
- Delegates auth lifecycle to auth broker + token cache.

## Token Extraction Strategy

Use Playwright request interception:
1. Launch browser context (load `storage_state` if present).
2. Navigate to `https://cellar.innovint.us`.
3. Complete login when needed.
4. Listen for requests to `https://sutter.innovint.us/**`.
5. Capture `Authorization: Bearer ...` from first matching request.
6. Parse JWT `exp`.
7. Persist encrypted `storage_state`.
8. Close browser.

Rationale: robust against SPA internal key changes.

## Refresh Policy

- Token invalid when `now >= exp - 60`.
- On `401/403`: refresh once, retry once.
- If retry still fails: require interactive reconnect.

## MCP Tools

1. `innovint.connect`
- Performs login (headed by default unless overridden).
- Extracts/stores token and returns expiration metadata.

2. `innovint.list_lots`
- Wraps `GET /wineries/{winery_id}/lotsContentsAgg`.
- Parameters:
  `winery_id`, `archived`, `case_goods_lot`, `fruit_lot`, `include_full_lot`,
  `include_intended_use_allocations`, `include_work_orders`,
  `min_component_percent`, `offset`, `size`, `sort`.

3. `innovint.disconnect`
- Deletes encrypted auth state for profile.

4. `innovint.raw_request` (developer mode)
- Generic API wrapper.
- Mutating requests disabled unless `ALLOW_MUTATIONS=true`.

## Security Model

- Never log `Authorization` headers.
- Encrypt token cache and browser state at rest.
- Expose explicit disconnect to wipe state.
- Restrict mutation endpoints behind environment guard.

## Python Stack (Default Proposal)

- Python: `3.11+`
- Packaging/runtime: `uv` + `pyproject.toml`
- MCP SDK: official Python MCP SDK (`mcp`)
- Browser automation: `playwright` (Python)
- HTTP client: `httpx`
- Validation/settings: `pydantic` + `pydantic-settings`
- JWT parsing: `pyjwt` (decode without verification for `exp` only)
- File crypto at rest: `cryptography` with `Fernet`
- Test framework: `pytest` + `pytest-asyncio`
- Lint/format/type: `ruff` + `mypy`

## Locked Implementation Choices

- Runtime model: asyncio-first implementation across auth, API client, and MCP tools.
- API policy: conservative `httpx` timeouts and transient-error retries, plus auth-refresh retry on `401/403`.
- Mutations: disabled by default via `ALLOW_MUTATIONS=false`.

## Project Structure (Python)

`src/innovint_mcp/`
- `auth/playwright_auth.py`
- `auth/token_cache.py`
- `auth/crypto_store.py`
- `api/client.py`
- `api/endpoints.py`
- `mcp/server.py`
- `mcp/tools.py`
- `config/settings.py`
- `main.py`

`tests/`
- `test_token_expiry.py`
- `test_refresh_singleflight.py`
- `test_401_recovery.py`
- `test_storage_state_reuse.py`

## Environment Variables

- `INNOVINT_BASE_URL=https://cellar.innovint.us`
- `INNOVINT_API_BASE=https://sutter.innovint.us`
- `AUTH_STATE_DIR=./.auth`
- `ENCRYPTION_KEY=...`
- `PLAYWRIGHT_HEADLESS=true|false`
- `ALLOW_MUTATIONS=false`
- `LOG_LEVEL=INFO`

## Testing Checklist

- JWT `exp` parsing and stale-window logic.
- Single-flight refresh under concurrency.
- `401/403` recovery refreshes once and retries once.
- Encrypted `storage_state` reused across restarts.
- Redaction of sensitive headers in logs.

## Hardening Checklist

- Add timeout defaults and retry/backoff for transient errors.
- Pin Playwright browser version in CI.
- Endpoint allowlist for production mode.
- Structured logging with secret redaction.
