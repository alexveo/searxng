# Diagnostics and Configuration

Sources: https://docs.searxng.org/admin/ and https://docs.searxng.org/admin/settings/settings.html

1. Clarify the symptom and determine which MCP and which SearXNG instance are being used, based on current configuration and available environment tools. Do not treat addresses and status as permanent.
2. Separately check MCP registration and connectivity, API availability of the instance, and perform a test search. When necessary, check `/config`, engine messages, container status, and logs without exposing secrets.
3. Distinguish between network errors, 403 responses, disabled formats, CAPTCHA, and partial engine failures. Do not conclude the cause from a single symptom alone.
4. When changes are required, propose specific actions, expected effects, and consequences. Obtain user consent before modifying settings, restarting, updating, or removing containers. Preserve existing data and configuration, and verify the state after agreed actions. Do not weaken protection or expose the service without separate consent.