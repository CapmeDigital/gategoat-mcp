# Installing GateGoat MCP

GateGoat is a hosted remote MCP server. There is nothing to clone, build or install, and no API key.

1. Add this server to the MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "gategoat": {
      "type": "streamableHttp",
      "url": "https://gategoat.com/api/mcp"
    }
  }
}
```

2. The first tool call needs sign-in. The client opens a GateGoat page in the browser. The user chooses **Create workspace** (or **Join or reconnect** with an invitation or recovery code) and approves access. Ask the user to save the recovery code shown there.

3. Check the connection by calling `get_workspace`.

Do not ask the user for an API key or environment variables; GateGoat uses OAuth only. If sign-in fails, the user can write to hello@gategoat.com.
