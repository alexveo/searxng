# Direct Search API

Source: https://docs.searxng.org/dev/search_api.html

Set the instance address from configuration, MCP diagnostics, or the user's response. Do not assume that the MCP address and the SearXNG address are the same. If MCP is unavailable, check previously provided user information and local configuration. When accessing your own server, read its settings or container metadata without making changes. Do not print or transmit secrets in diagnostic requests. If a trusted address is not configured, ask the user for it. Do not select a public instance on your own.

`GET /search` and `POST /search` accept `q`; POST uses `application/x-www-form-urlencoded`. Main parameters: `categories`, `language`, `pageno`, `time_range`, `safesearch`, `format`. The API also supports engine selection; verify exact parameters and allowed values against the current documentation and the instance's `/config`. Time range filters depend on engine support.

Request `format=json` and check the HTTP status, JSON body, and per-engine errors. The format must be enabled in the server settings: a 403 response may indicate that the format is disabled, but this should not be assumed without diagnostics. CSV and RSS alternatives also depend on the settings. Encode parameters using the HTTP client rather than manual string concatenation.

Do not modify settings to enable a format without the user's consent. If the API is unavailable or JSON is disabled, explain the limitation and suggest the next safe step. Do not return an unverified result.