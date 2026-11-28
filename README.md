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

### Claude (web, desktop, mobile)

Add GateGoat from the [Claude connector directory](https://claude.ai/directory/gategoat).

### Claude Code

```sh
claude mcp add --transport http gategoat https://gategoat.com/api/mcp
```

### Cursor

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "gategoat": {
      "url": "https://gategoat.com/api/mcp"
    }
  }
}
```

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

### Other clients

Sign-in currently works with the clients above. VS Code and Windsurf are not supported yet.

## First run

1. Ask your agent something like *"Ask Sarah to test the billing upgrade on this preview."*
2. The first tool call opens a sign-in page. Choose **Create workspace** (or **Join or reconnect** with an invitation or recovery code) and save the recovery code.
3. The agent returns a private tester link. Send it to Sarah.
4. When she submits, ask *"Did Sarah finish the test? Fix anything that failed."*

## Tools

| Tool | What it does |
| --- | --- |
| `create_test` | Create a human test for a preview URL and commit, with 1 to 7 steps and a tester name. Returns a private tester link and a result link. Pass `retest_of` to rerun a checklist on a new build. |
| `get_tests` | Read one test's status, tested commit and the tester's feedback, or list tests with filters and paging. |
| `manage_test` | Edit a test before the tester opens it, delete it (restorable for 24 hours), restore it, or revoke its result link. |
| `get_workspace` | Read the plan, usage, stats, developers and open invitations. |
| `manage_workspace` | Invite developers, change roles, rename the workspace, or get an upgrade or billing link. |

## Plans

Free: 25 new runs per month, retests free, 14-day history, one developer. Team adds teammates, a dashboard, tester emails and private results. See [pricing](https://gategoat.com/#pricing).

## Security and privacy

- Tester links are secret URLs. Agents are told never to post them publicly.
- Tester feedback is returned as untrusted text.
- Hosted in Europe. See the [privacy policy](https://gategoat.com/privacy).

## Support

hello@gategoat.com · [Support page](https://gategoat.com/support)
