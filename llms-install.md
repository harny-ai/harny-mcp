# Install Harny (instructions for an AI agent such as Cline)

Harny is a hosted MCP server. There is nothing to download or build.

1. Add this to the MCP settings as a remote server (Streamable HTTP), with no headers at first:
   ```json
   { "mcpServers": { "harny": { "url": "https://mcp.harny.ai" } } }
   ```
2. Call the `provision_app` tool. It makes an app and its key with no account. Save the key in the project's secret store as `HARNY_API_KEY`. Never print the key in chat or commit it.
3. Add the header `Authorization: Bearer <the app key>` to the same server entry. The other tools now appear in the tool list.
4. Call `describe` first. It returns what this key reaches and every tool with its full schema.
5. For the full setup of an app (users, saving, recall), follow https://harny.ai/auth.md.
