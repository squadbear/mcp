# SquadBear MCP server

[SquadBear](https://squadbear.com/) is an HR system for leave, time tracking, attendance, people
records, processes and team health. Its MCP server lets an AI assistant work in your SquadBear
workspace with your own account and your own permissions.

- **Endpoint:** `https://app.squadbear.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in)
- **US and Asia-Pacific workspaces:** use `https://app.us.squadbear.com/mcp` or
  `https://app.apac.squadbear.com/mcp`. SquadBear shows the right address under **Connect an assistant**.
- **Product page:** <https://squadbear.com/mcp/>
- **Setup guide:** <https://squadbear.com/docs/getting-started/connect-an-agent/>

This repository holds the registry entry and the connection instructions. The server is hosted by
SquadBear, so there is nothing to install or run. You need a SquadBear workspace; workspaces with up
to 5 people are free.

## Connect

**Claude (web and desktop).** Customize, Connectors, Add custom connector, then paste
`https://app.squadbear.com/mcp`. [Guide](https://squadbear.com/integrations/claude/)

**Claude Code**

```bash
claude mcp add --transport http squadbear https://app.squadbear.com/mcp
```

**Gemini CLI**

```bash
gemini mcp add --scope user --transport http squadbear https://app.squadbear.com/mcp
```

**Codex.** Add this to `~/.codex/config.toml`, then run `codex mcp login squadbear`.

```toml
[mcp_servers.squadbear]
url = "https://app.squadbear.com/mcp"
```

**Cursor.** See the [Cursor guide](https://squadbear.com/integrations/cursor/).

**ChatGPT** uses its own address with a smaller set of tools: `https://app.squadbear.com/mcp/chatgpt`.
[Guide](https://squadbear.com/integrations/chatgpt/)

## Try it

- "How many vacation days do I have left?"
- "Request next Friday off."
- "Who's out on my team next week?"
- "Log 2 hours on Platform v2 today."
- "Which leave requests are waiting for me?"

## Permissions and safety

- The assistant acts as the person who signed in. It can do what that person's role allows, and
  nothing more.
- You choose the scopes when you connect. You can disconnect at any time in SquadBear.
- Sensitive changes, such as erasing a person or changing workspace settings, wait until you approve
  them in SquadBear. The assistant cannot approve them.
  [How review works](https://squadbear.com/docs/agents/review-assistant-changes/)
- Actions go to the same audit log as the web app.

[Privacy policy](https://squadbear.com/privacy/) · [Security](https://squadbear.com/security/) ·
[Terms](https://squadbear.com/terms/)

## Support

Questions and problems: <hello@squadbear.com>. Please do not put employee data in a public issue.
