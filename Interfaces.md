# Interfaces

All interfaces run the same agent and share sessions, memory, skills, and configuration.

## Terminal UI

```bash
jettstui              # or: jettstui --tui
```

<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/tui-chat.png" alt="Terminal UI" width="100%">

Streaming responses, a multiline composer with slash-command and path completion, live tool activity, approval and clarify prompts, a session orchestrator (`/sessions`), image paste, voice mode, skins (`/skin`), and pets. The classic prompt_toolkit REPL is available as `jettstui chat`.

## Desktop app

```bash
jettstui desktop      # builds on first run, then launches
```

On Windows the one-line installer builds the app and adds **JettsTUI** to the Start menu and the Desktop, so you can open it like any other app. Sign-in providers (ChatGPT, MiniMax, xAI, Google Antigravity, ...) connect from the app's provider list without a terminal.

<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/desktop-home.png" alt="Desktop app dark" width="100%">

<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/desktop-chat.png" alt="Desktop app conversation" width="100%">

Chat transcript with tool cards, projects and folders, file previews, review pane, integrated terminal, command palette, model picker, settings for providers/tools/skills/channels, and light and dark themes. The app spawns a headless `jettstui serve` backend. Development: `cd apps/desktop && npm run dev`.

## Web dashboard

```bash
jettstui dashboard            # http://127.0.0.1:9119
jettstui dashboard --port 0   # pick a free port
jettstui dashboard --status   # list running dashboards
jettstui dashboard --stop     # stop them
```

<table>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/kanban.png" alt="Kanban board"><br><sub>Kanban board</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/models.png" alt="Models"><br><sub>Models</sub></td></tr>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/cron.png" alt="Cron jobs"><br><sub>Cron jobs</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/skills.png" alt="Skills"><br><sub>Skills</sub></td></tr>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/channels.png" alt="Messaging channels"><br><sub>Messaging channels</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/mcp.png" alt="MCP servers"><br><sub>MCP servers</sub></td></tr>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/plugins.png" alt="Plugins"><br><sub>Plugins</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/config.png" alt="Config editor"><br><sub>Config editor</sub></td></tr>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/logs.png" alt="Logs"><br><sub>Logs</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/system.png" alt="System"><br><sub>System</sub></td></tr>
<tr><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/profiles.png" alt="Profiles"><br><sub>Profiles</sub></td><td width="50%"><img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/dashboard/webhooks.png" alt="Webhooks"><br><sub>Webhooks</sub></td></tr>
</table>

The dashboard binds to loopback and uses a per-run session token. Its **Chat** page embeds the real TUI over a PTY.

## Messaging platforms

See [Messaging gateway](Messaging-Gateway).

## Editors, APIs, and scripts

| Surface | Command |
| --- | --- |
| VS Code / Zed / JetBrains (ACP) | `jettstui acp` |
| MCP server for other hosts | `jettstui mcp serve` |
| OpenAI-compatible HTTP API | enable the `api_server` platform in `jettstui gateway setup` |
| One-shot prompt | `jettstui -z "prompt"` |
| Non-interactive chat | `jettstui chat -q "prompt" -Q` |
| Send to a platform from scripts | `jettstui send` |
