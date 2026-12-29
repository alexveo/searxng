<p align="center"><a href="README.md">English</a> | <a href="README.ru.md">Русский</a></p>

# SearXNG Skill

Privacy-focused web search skill that uses your own SearXNG instance through MCP or the direct Search API.

The skill works with any MCP-compatible agent.

## What it does

- Performs web searches via SearXNG (MCP or HTTP API)
- Supports engine selection, categories, language filters, time ranges, and image search
- Reads result pages and verifies key claims with source links
- Reports incomplete results, engine failures, and CAPTCHA blocks instead of hiding them
- Provides diagnostics for MCP connectivity, API availability, and instance configuration

## Requirements

- An MCP-compatible agent
- A running SearXNG instance under your control

## Dependencies

This skill requires a working [SearXNG](https://github.com/searxng/searxng) instance. It does not include or host SearXNG.

You can install SearXNG in different ways. See the official guide:  
https://docs.searxng.org/admin/installation.html

**Important:** Enable JSON output in your SearXNG `settings.yml`:

```yaml
search:
  formats: [html, json]
```

## Installation

1. Clone this repository.
2. Copy the `searxng/` directory into your agent's skills folder.
3. Reload skills.

The skill is **user-invoked only** (`disable-model-invocation: true`). Call it explicitly by ID:

```
Load skill searxng and search for...
```

## Usage

Call the skill and provide your query:

```text
@searxng Search for recent comparisons of note-taking apps
```

The skill uses MCP by default. If MCP is unavailable, it falls back to the Search API of the same trusted SearXNG instance. Other search providers are used only with your explicit consent.

## Version

0.1.0
