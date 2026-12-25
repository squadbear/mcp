# SquadBear HR MCP server

[SquadBear](https://squadbear.com/) is HR software for leave management, time off (PTO), time tracking,
timesheets, attendance and employee records. This MCP server connects it to Claude, ChatGPT, Cursor and other
AI assistants. The assistant works with your own account and your own permissions.

- **Endpoint:** `https://app.squadbear.com/mcp` (Streamable HTTP, OAuth 2.1 sign-in)
- **US and Asia-Pacific workspaces:** use `https://app.us.squadbear.com/mcp` or
  `https://app.apac.squadbear.com/mcp`. SquadBear shows the right address under **Connect an assistant**.
- **Plans:** every plan, also the free one for up to 5 people
- **Product page:** <https://squadbear.com/mcp/>
- **Setup guide:** <https://squadbear.com/docs/getting-started/connect-an-agent/>

SquadBear hosts the server, so there is nothing to install or run. You need a SquadBear workspace.

## What you can ask

**Employees**

- "How many vacation days do I have left?"
- "Request next Friday off."
- "Who's out on my team next week?"
- "Log 2 hours on Platform v2 today."

**Managers**

- "Which leave requests are waiting for me?"
- "Who can work next week?"
- "Show my team's hours by project for this month."

**HR and admins**

- "Who hasn't signed the remote work policy?"
- "Start onboarding for Julia."
- "How much unused leave do we owe?"

## What it covers

| Area | What an assistant can do |
| --- | --- |
| Leave management | Check balances, request time off, approve or refuse requests, see the absence calendar and public holidays |
| Time tracking | Log hours, fill and submit timesheets, approve them, report hours by person or project |
| Attendance | Clock in and out, ask for a correction, see who is in |
| Employee records | Add and invite people, manage teams, publish policies and follow the signatures |
| Onboarding and offboarding | Start a process and follow its steps |
| Performance and goals | Draft a review for its author to check, set goals and post updates |
| Team health | Run health checks and retrospectives |

[Every tool, with who may use it](https://squadbear.com/docs/agents/tools/)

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

## Permissions and safety

- The assistant acts as the person who signed in. It can do what that person's role allows, and
  nothing more.
- You choose the scopes when you connect. You can disconnect at any time in SquadBear.
- Bigger changes, such as refusing leave, starting a process, changing a role or erasing a person, wait until
  you approve them in SquadBear. The assistant cannot approve them.
  [How review works](https://squadbear.com/docs/agents/review-assistant-changes/)
- Actions go to the same audit log as the web app.

[Privacy policy](https://squadbear.com/privacy/) · [Security](https://squadbear.com/security/) ·
[Terms](https://squadbear.com/terms/)

## Support

Questions and problems: <hello@squadbear.com>. Please do not put employee data in a public issue.
