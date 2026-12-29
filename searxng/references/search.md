# Search Syntax and Capabilities

Source: https://docs.searxng.org/user/search-syntax.html

- `!wp paris` selects the Wikipedia engine, `!images ...` selects the images category, `!map ...` selects maps. Modifiers can be combined; their effect unions the selected categories and engines.
- `:fr !wp ...` sets a language filter. The availability of engines, categories, and abbreviations must be checked in the settings or via `/config` of the specific instance: the general documentation list does not guarantee availability.
- `!!wfr ...` redirects the query directly to an external service; `!! ...` redirects to the first result. These are external redirects with privacy implications. Do not use them automatically for normal searches through the API.
- Special queries and plugins depend on the enabled settings.
- `site:` and other operators of specific search engines may not be supported by all engines. Verify results and do not promise exact filtering.
- Prefer passing category, language, time range, page, and engine parameters through the corresponding MCP fields when available. For image search, request the full result format when image/thumbnail URLs are needed.
- **Explicit engine control:** The `searxng_web_search` tool supports the `engines` parameter (comma-separated list). Example: `engines: "google,bing,duckduckgo"`. This allows restricting the search to only the specified engines. To exclude an engine, simply omit it from the list.
- Before using specific engines, it is recommended to call `searxng_instance_info` (with `includeEngines: true`) to obtain the current list of available and enabled engines on the instance.
- Not all engines support `time_range`. When both `engines` and `time_range` are provided, SearXNG will reject the request if any of the selected engines does not advertise time-range support via `/config`.
- An empty response, a disabled engine, and an engine error are different states. Check error messages and do not present an incomplete selection as exhaustive.