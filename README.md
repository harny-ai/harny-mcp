# Harny MCP server

[![Harny MCP connector](https://glama.ai/mcp/connectors/ai.harny/harness/badges/score.svg)](https://glama.ai/mcp/connectors/ai.harny/harness)

Per-user memory, connected accounts, permitted actions and the action record for your agents.

Harny gives the agent inside your app, for each user: a memory of that user that stays accurate as facts change, their connected accounts (mail, calendar, files, notes, chat), actions on those accounts inside permissions you set, and a record of every action. One API key, your own model.

Server address: `https://mcp.harny.ai` (Streamable HTTP, hosted by Harny; nothing to install or run).

## Connect

With no key the server offers one tool, `provision_app`, which makes an app and its key with no account. Put the key in your project's secret store as `HARNY_API_KEY`. To use the other tools, send `Authorization: Bearer <key>`.

```json
{
  "mcpServers": {
    "harny": {
      "url": "https://mcp.harny.ai",
      "headers": { "Authorization": "Bearer <your app key>" }
    }
  }
}
```

Setup guide for coding agents: https://harny.ai/auth.md. Agent-readable index: https://harny.ai/llms.txt.

## Tools

12 tools. Full list with descriptions: https://harny.ai/docs/mcp/tools.

| Group | Tools |
| --- | --- |
| Organization | `describe`, `get_snippet`, `list_tools` |
| Apps and keys | `provision_app`, `get_claim_link`, `get_setup_bundle` |
| Memory | `assemble_context`, `ingest_text`, `action_history` |
| Members and access | `provision_user`, `configure_oauth` |
| Debugging | `diagnose` |

## Also from Harny

- Python SDK: `pip install harny` (https://pypi.org/project/harny/)
- TypeScript SDK: `npm install @harny/sdk` (https://www.npmjs.com/package/@harny/sdk)
- Agent skills and Claude plugin: https://github.com/harny-ai/skills
- Official MCP Registry: `ai.harny/harness`

Privacy: https://console.harny.ai/privacy. Terms: https://console.harny.ai/terms. Support: support@harny.ai. License: Apache-2.0.
