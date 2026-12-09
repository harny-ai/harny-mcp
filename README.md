# Harny MCP server

[![Harny MCP connector](https://glama.ai/mcp/connectors/ai.harny/harness/badges/score.svg)](https://glama.ai/mcp/connectors/ai.harny/harness)

Harny gives every customer of your app their own AI agent, one that knows that customer and acts for them. This server gives your AI agent the tools: per-user memory that stays accurate as facts change, connected accounts, permitted actions and the record of every action. One API key, your own model.

Server address: `https://mcp.harny.ai` (Streamable HTTP, hosted by Harny; nothing to install or run).

## Try it

```
tools/list, no key                      -> provision_app (the only tool offered)
ingest_text, with a person's key        {"content": "Nadia's Acme budget is 40k."}
                                        -> "Text content ingested", status "ingested"
assemble_context, with a person's key   {"query": "What is Nadia's Acme budget?"}
                                        -> blocks[0].content: "Nadia's Acme budget is 40k."
```

A person's key (`fsk_`) comes from the `provision_user` tool.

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
