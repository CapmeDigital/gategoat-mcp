<p align="center">
  <img src="assets/gategoat.png" alt="GateGoat" width="96" height="96">
</p>

# GateGoat MCP

User acceptance testing from your coding agent. Your agent asks a person to check a preview build, they click through a short checklist in the browser, and the pass or fail result per step comes back to the agent. The agent fixes what failed and requests a retest.

GateGoat is a hosted MCP server. There is nothing to install or run. You add one URL to your MCP client and sign in once in the browser.

```
https://gategoat.com/api/mcp
```

- Transport: Streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration. No API key.
- Testers never need an account. The Free plan runs without a GateGoat account.

[Website](https://gategoat.com) · [Docs](https://gategoat.com/docs) · [Agent guide](https://gategoat.com/docs/agents) · [Demo](https://gategoat.com/demo)

> This repository holds the public docs and directory metadata for GateGoat. The service itself is operated by Capme Digital GmbH and is not open source.

## Install

[![Add to Claude](https://img.shields.io/badge/Claude-Add_connector-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/directory/gategoat)
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install_MCP-000000?style=flat-square&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=gategoat&config=eyJ1cmwiOiJodHRwczovL2dhdGVnb2F0LmNvbS9hcGkvbWNwIn0=)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=gategoat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgategoat.com%2Fapi%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_MCP-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=gategoat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgategoat.com%2Fapi%2Fmcp%22%7D)
[![GateGoat MCP connector](https://glama.ai/mcp/connectors/com.gategoat/gategoat/badges/score.svg)](https://glama.ai/mcp/connectors/com.gategoat/gategoat)

### Claude (web, desktop, mobile)

Add GateGoat from the [Claude connector directory](https://claude.ai/directory/gategoat).

### Claude Code

```sh
claude mcp add --transport http gategoat https://gategoat.com/api/mcp
```

### Cursor

[Install in Cursor](https://cursor.com/en/install-mcp?name=gategoat&config=eyJ1cmwiOiJodHRwczovL2dhdGVnb2F0LmNvbS9hcGkvbWNwIn0=) in one click, or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "gategoat": {
      "url": "https://gategoat.com/api/mcp"
    }
  }
}
```

### VS Code

[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=gategoat&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgategoat.com%2Fapi%2Fmcp%22%7D) in one click, or run **MCP: Add Server** from the Command Palette, choose **HTTP** and paste `https://gategoat.com/api/mcp`.

### Codex

`~/.codex/config.toml`

```toml
[mcp_servers.gategoat]
url = "https://gategoat.com/api/mcp"
```

### Gemini CLI

```sh
gemini extensions install https://github.com/CapmeDigital/gategoat-mcp
```

or

```sh
gemini mcp add --transport http gategoat https://gategoat.com/api/mcp
```

### ChatGPT (web)

Open **Plugins**, choose **+** and then **Add custom MCP server**. Paste `https://gategoat.com/api/mcp`, set authentication to **OAuth**, choose **Create as a plugin** and install it.

### Cline

Open the MCP Servers panel, choose **Remote Servers**, name it `gategoat` and paste `https://gategoat.com/api/mcp`. Or add it to `cline_mcp_settings.json`:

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

Cline opens the GateGoat sign-in in your browser on first use.

### Zed

Add GateGoat under `context_servers` in your Zed settings:

```json
"context_servers": {
  "gategoat": {
    "url": "https://gategoat.com/api/mcp"
  }
}
```

Zed opens the GateGoat sign-in in your browser on first use.

### Antigravity

Add GateGoat to `~/.gemini/config/mcp_config.json` (or `.agents/mcp_config.json` in a workspace):

```json
{
  "mcpServers": {
    "gategoat": {
      "serverUrl": "https://gategoat.com/api/mcp"
    }
  }
}
```

Then choose **Authenticate** on the server in Customizations (app) or under `/mcp` (CLI).

### JetBrains (Junie)

Add GateGoat to `~/.junie/mcp/mcp.json` (or `.junie/mcp/mcp.json` in a project):

```json
{
  "mcpServers": {
    "gategoat": {
      "url": "https://gategoat.com/api/mcp"
    }
  }
}
```

### Other clients

Any MCP client with OAuth support should work with the same URL, including Windsurf, Copilot CLI, Kiro and Goose. The sign-in page shows which app is asking. If sign-in fails, use **Send this error to GateGoat** on the error page or write to hello@gategoat.com.

## First run

1. Ask your agent something like *"Ask Sarah and Tom to test the billing upgrade on this preview."*
2. The first tool call opens a sign-in page. Choose **Create workspace** (or **Join or reconnect** with an invitation or recovery code) and save the recovery code.
3. The agent returns one private tester link. Send it to Sarah and Tom (on Team, GateGoat emails them). Each person enters their first name and answers on their own.
4. When the result is in, ask *"Did the test pass? Fix anything that failed."* If anyone fails a step, the test fails.

## Tools

| Tool | What it does |
| --- | --- |
| `create_test` | Create a human test for a preview URL and commit, with 1 to 10 steps, the steps' `language` (ISO 639-1 code such as `en` or `de`; the tester page is German for `de`, English otherwise) and optionally `testers` (names or email addresses). Returns one private tester link for one or many people and a result link. Pass `retest_of` to rerun a checklist on a new build. |
| `get_tests` | Read one test's status, tested commit, each tester's answer, feedback and screenshots (up to 5 per failed step, returned as images the agent can look at), or list tests with filters and paging. |
| `manage_test` | Edit a test before anyone starts it, add testers, remove one person's answers (restorable for 24 hours), delete it (restorable for 24 hours), restore it, or revoke its result link. |
| `get_workspace` | Read the plan, usage, stats, developers and open invitations. |
| `manage_workspace` | Invite developers, change roles, rename the workspace, or get an upgrade or billing link. |

## Plans

Free: a monthly run allowance for one developer, retests included. Team adds teammates, a dashboard, tester emails and private results. Current limits and prices are on the [pricing page](https://gategoat.com/pricing).

## Security and privacy

- Tester links are secret URLs. Agents are told never to post them publicly.
- Tester feedback and screenshots are returned as untrusted content.
- Hosted in Europe. See the [privacy policy](https://gategoat.com/privacy).

## Support

hello@gategoat.com · [Support page](https://gategoat.com/support)
