# Copilot Telegram Bot

**Use GitHub Copilot from Telegram, with your real project context.**

Send a task from your phone, let Copilot work in a selected local project, and approve sensitive actions with a tap. Built on the `github-copilot-sdk`, this is a focused, single-user bridge between Telegram and GitHub Copilot.

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![SDK](https://img.shields.io/badge/Copilot_SDK-v1.0.0-black)
![Manager](https://img.shields.io/badge/uv-managed-purple)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Highlights

- **Remote project work** — choose a workspace, send text or images, and follow Copilot's responses and tool activity in Telegram.
- **Native Copilot controls** — switch between Plan, Edit, and Autopilot modes; choose models; use custom agents, skills, and project instructions.
- **Session continuity** — resume earlier sessions, inspect context and usage, or export a conversation when you need it.
- **Permission-aware automation** — bounded read-only actions proceed automatically; writes, shell commands, MCP calls, URLs, and other sensitive actions need your approval.

## Quick start

### Prerequisites

1. Python 3.11+
2. [uv](https://github.com/astral-sh/uv)
3. A GitHub account with access to GitHub Copilot

### Authenticate with GitHub

The Python SDK includes a compatible Copilot CLI runtime, so a separate CLI installation is not required to run the bot. Choose one authentication method:

**Copilot CLI login (recommended for local use)**

Install the current CLI package (requires Node.js 22+), start it, and enter `/login`:

```bash
npm install -g @github/copilot
copilot
```

**Fine-grained token**

Set `GITHUB_TOKEN` in `.env` to a fine-grained personal access token with the **Copilot Requests** account permission. Classic `ghp_` personal access tokens are not supported.

### Install and run

```bash
git clone https://github.com/julianchun/copilot-telegram-bot
cd copilot-telegram-bot
uv sync
cp .env.example .env
```

Set the required values in `.env`:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_from_botfather
ALLOWED_USER_ID=your_telegram_user_id
WORKSPACE_ROOT=/absolute/path/to/your/projects
```

Then start the bot:

```bash
uv run main.py
```

Open Telegram and send `/start` to select a project.

> **Safety by default:** project selection, session resume, and automatically approved reads are restricted to `WORKSPACE_ROOT` and optional `GRANTED_PROJECTS`. Other sensitive actions require explicit approval. Only `ALLOWED_USER_ID` can use the bot.

## Commands

### Core workflow

| Command | Description |
| :--- | :--- |
| `/start` | Open the dashboard and select a project. |
| `/plan` | Switch to Plan mode for exploration and architecture. |
| `/edit` | Switch to Edit mode for implementation work. |
| `/autopilot` | Switch to Autopilot mode for more autonomous execution. |
| `/cancel` | Cancel an in-progress request. |
| `/help` | Show context-aware help and live status. |

### Sessions and context

| Command | Description |
| :--- | :--- |
| `/model` | Switch the model while preserving conversation history. |
| `/clear` | Reset the current conversation. |
| `/resume` | Browse and continue previous Copilot sessions. |
| `/attach <session_id\|last>` | Resume a specific session or the most recently modified session. |
| `/session` | View session details, workspace files, and the current plan. |
| `/share` | Export the full session as a Markdown file. |
| `/usage` | View AI credits, model token breakdowns, and quota snapshots. |
| `/context` | View model context and token usage. |

### Customize Copilot

| Command | Description |
| :--- | :--- |
| `/agent` | Select, clear, or reload specialized custom agents from `.agent.md` files. |
| `/skills` | Browse, inspect, or reload reusable skills. |
| `/instructions` | View, clear, or generate `.github/copilot-instructions.md`. |
| `/init` | Ask Copilot to generate project instructions. |
| `/allowall` | Toggle auto-approval for eligible permission prompts in the current session. |

### System and files

| Command | Description |
| :--- | :--- |
| `/ls` | List files in the current directory. |
| `/cwd` | Show the current working directory. |
| `/ping` | Check the bot, session, and SDK RPC state. |

## Permissions and Autopilot

Read-only file actions that stay within allowed workspace roots are approved automatically. The bot asks for confirmation before it opens URLs, runs shell commands, writes files, calls MCP tools, changes memory, runs hooks, or invokes custom tools.

```text
Copilot wants to run a shell command
          ↓
Telegram shows: [✅ Allow] [❌ Deny]
          ↓
You decide whether Copilot continues
```

Autopilot mode still requests approval for sensitive actions. For a trusted session, use `/allowall` to auto-approve eligible non-URL permission prompts. URL permission requests always need explicit approval.

## Configuration

### Environment variables

| Variable | Required | Description |
| :--- | :---: | :--- |
| `TELEGRAM_BOT_TOKEN` | Yes | Token created with BotFather. |
| `ALLOWED_USER_ID` | Yes | Telegram user ID allowed to use the bot. |
| `WORKSPACE_ROOT` | Yes | Root directory containing projects the bot may access. |
| `GRANTED_PROJECTS` | No | Additional allowed paths, separated by commas. |
| `GITHUB_TOKEN` | No | Fine-grained token with the **Copilot Requests** account permission; overrides stored CLI credentials. |
| `MCP_CONFIG_PATH` | No | MCP config path; defaults to `~/.copilot/mcp-config.json`. |

If `GITHUB_TOKEN` is not set, the SDK uses credentials saved by the Copilot CLI `/login` flow.

### MCP integration

Connect [Model Context Protocol](https://modelcontextprotocol.io/) servers to give Copilot additional tools, such as databases, APIs, or internal services. Both local subprocess servers and remote HTTP/SSE endpoints are supported.

Create `~/.copilot/mcp-config.json`, or set `MCP_CONFIG_PATH` to another location:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "local",
      "command": "node",
      "args": ["./my-mcp-server.js"],
      "tools": ["*"],
      "env": { "API_KEY": "your-key" }
    },
    "remote-server": {
      "type": "http",
      "url": "https://my-mcp-endpoint.example.com",
      "headers": { "Authorization": "Bearer token" },
      "tools": ["*"]
    }
  }
}
```

| Type | Fields | Use case |
| :--- | :--- | :--- |
| `local` / `stdio` | `command`, `args`, `env`, `working_directory` | Local process started as a subprocess. |
| `http` / `sse` | `url`, `headers` | Remote MCP endpoint. |

Use `"tools": ["*"]` to expose every server tool, or list individual tool names. The bot starts normally when no MCP configuration is present.

### Agents, skills, and project instructions

- Custom agents are discovered from project and personal `.agent.md` files. They work independently of the active Plan, Edit, or Autopilot mode.
- Skills are loaded from `.github/skills`, `.claude/skills`, `.agents/skills`, `~/.copilot/skills`, and `~/.agents/skills`.
- Project instructions live at `.github/copilot-instructions.md`. `/instructions` can view, clear, or generate them; `/init` generates them directly.

## Architecture

<details>
<summary><strong>Click to expand technical details</strong></summary>

The bot uses a three-layer, event-driven design:

- **[src/core/](src/core/)** — Copilot SDK lifecycle, sessions, events, permissions, usage, filesystem access, and Git state.
- **[src/handlers/](src/handlers/)** — Telegram command, message, and inline-button handlers.
- **[src/ui/](src/ui/)** — Telegram menus, formatting, streamed output, and session export.

It uses `github-copilot-sdk` v1.0.0 with the SDK's stdio runtime transport. SDK events surface assistant messages, tool execution, session lifecycle, context compaction, usage, and sub-agent activity in Telegram. The permission bridge auto-approves bounded reads and routes sensitive requests through inline approval buttons.

</details>

## Limitations

- **Single-user only** — designed for one `ALLOWED_USER_ID`.
- **Project switching starts a new session** — the SDK needs a fresh `CopilotClient` process for each working directory.
- **Session resume is not live remote control** — `/resume` continues a previous session from Telegram, but does not mirror messages with another Copilot UI or terminal session in real time.

## License

MIT
