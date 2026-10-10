<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/brand/banner.png" alt="JettsTUI" width="100%">

**JettsTUI** is a terminal-first AI workspace: one agent runtime behind a full-screen TUI, a desktop app, a web dashboard, and 29 messaging platforms. It runs tools, remembers across sessions, learns skills, delegates to subagents, and runs scheduled jobs.

<img src="https://raw.githubusercontent.com/Raioshok/JETTS-TUI/main/docs/assets/screenshots/tui-chat.png" alt="JettsTUI terminal UI" width="100%">

## Start here

1. [Installation](Installation) — one script for Linux, macOS, WSL2, and Windows.
2. [Quick start](Quick-Start) — pick a model and have your first conversation.
3. [Interfaces](Interfaces) — TUI, desktop app, web dashboard, and messaging.

## Reference

- [CLI reference](CLI-Reference) — all 60 commands and their subcommands
- [Slash commands](Slash-Commands) — all 93 in-conversation commands
- [Configuration](Configuration) — `config.yaml`, `.env`, and paths

## Feature guides

- [Models & providers](Models-and-Providers) — 45 providers, fallbacks, credential pools
- [Tools & toolsets](Tools-and-Toolsets) — terminal, browser, web, vision, code execution, and more
- [Skills & memory](Skills-and-Memory) — 182 skills, memory providers, curator
- [Automation](Automation) — subagents, kanban, cron, webhooks
- [Messaging gateway](Messaging-Gateway) — Telegram, Discord, Slack, WhatsApp, and more
- [Profiles](Profiles), [Plugins & MCP](Plugins-and-MCP), [Security](Security), [Docker](Docker)
- [Troubleshooting & FAQ](Troubleshooting)

## Everything JettsTUI does

### Interfaces

- **Full-screen terminal UI** (`jettstui`) — Ink/React TUI with streaming output, multiline composer, slash-command autocomplete, `@file` references, session switcher, live tool activity, approval prompts, and image paste.
- **Classic CLI** (`jettstui chat`) — prompt_toolkit REPL with Rich panels and themed spinners.
- **Desktop app** (`jettstui desktop`, or the Start menu on Windows) — Electron app with a chat transcript, projects, file previews, review pane, integrated terminal, command palette, and light/dark themes.
- **Web dashboard** (`jettstui dashboard`) — browser admin for sessions, models, logs, cron, skills, plugins, MCP, channels, webhooks, pairing, profiles, config, keys, and system health, plus the embedded TUI.
- **Messaging gateway** (`jettstui gateway`) — the same agent on 29 chat platforms with per-chat sessions.
- **Headless backend** (`jettstui serve`) — JSON-RPC/WebSocket server that powers the desktop app and remote clients.
- **Editor integration** (`jettstui acp`) — Agent Client Protocol server for VS Code, Zed, and JetBrains.
- **MCP server mode** (`jettstui mcp serve`) — expose JettsTUI to any MCP host.
- **OpenAI-compatible API server** — call the full agent from any OpenAI SDK.
- **One-shot and scripting** — `jettstui -z "prompt"`, `jettstui chat -q`, `jettstui send`, and a Python library (`AIAgent`).

### Models & providers

- **45 inference providers** built in as plugins, plus any OpenAI-compatible endpoint.
- **Sign-in providers** — ChatGPT/Codex, GitHub Copilot, Qwen, MiniMax, and xAI OAuth flows (`jettstui proxy` exposes them as a local OpenAI-compatible endpoint), plus **Google Antigravity**: sign in with a Google AI Pro / Ultra plan to use Gemini 3 and Claude.
- **Fallback providers** (`jettstui fallback`) tried automatically when the primary model fails.
- **Credential pools** (`jettstui auth`) — rotate several keys per provider with cooldown on rate limits.
- **Mixture of Agents** (`jettstui moa`) — fan a prompt out to reference models and aggregate.
- **Auxiliary models** — pin a separate model per side task (compression, vision, titles, session search, curator).
- **Provider routing, reasoning effort, service tiers, and context-length overrides** per model.
- **Live model discovery** — model lists come from the provider, not a hardcoded table.

### Tools

- **33 toolsets** — terminal, files, web search/extract, browser automation, vision, image and video generation, TTS, code execution, delegation, memory, todo, cron, clarify, session search, Home Assistant, Spotify, Discord, Feishu, and more.
- **Per-platform tool selection** with `jettstui tools` (curses UI) or `config.yaml`.
- **Tool search** — defer rarely-used tool schemas until the model asks for them.
- **Code execution** — Python scripts that call tools programmatically, cutting round-trips.
- **Browser automation** — local Chromium, Browserbase, Browser Use, or Firecrawl backends.
- **Computer use** (`jettstui computer-use`) — background desktop control via cua-driver on macOS, Windows, and Linux.
- **LSP integration** (`jettstui lsp`) — language-server diagnostics after edits.
- **Terminal backends** — Local, Docker, SSH, Modal, Managed Modal, Daytona, Singularity / Apptainer.

### Memory & learning

- **Built-in memory** — agent-curated `MEMORY.md` and `USER.md` that persist across sessions.
- **External memory providers** (`jettstui memory setup`) — Honcho, Mem0, Supermemory, ByteRover, Hindsight, Holographic, OpenViking, RetainDB.
- **Session search** — SQLite FTS5 over every past conversation, with summarization.
- **Skills** — 71 bundled and 111 optional skills; the agent can create and refine its own.
- **Skills hub** (`jettstui skills`) — browse, install, audit, update, publish, and tap skill sources.
- **Skill bundles** (`jettstui bundles`) — one alias that loads several skills.
- **Curator** (`jettstui curator`) — background maintenance that archives stale agent-made skills, with backups and rollback.
- **Journey** (`jettstui journey`) — timeline of learned skills and memories.
- **Project brain** (`jettstui brain`) — Obsidian vault the agent maintains for a project.
- **Context files** — `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, and `SOUL.md` personalities loaded automatically.

### Agents & automation

- **Subagents** — `delegate_task` spawns isolated workers, in parallel batches or in the background; orchestrators can spawn their own workers.
- **Kanban** (`jettstui kanban`) — durable multi-agent board with a dispatcher, profiles as workers, swarms, retries, and a circuit breaker.
- **Cron** (`jettstui cron`) — natural-language or cron-expression schedules, pre-run scripts, job chaining, and delivery to any platform.
- **Webhooks** (`jettstui webhook`) — subscriptions that turn incoming HTTP events into agent runs.
- **Goals and deliverable mode** — long-running objectives with tracked completion.
- **Projects** (`jettstui project`) — named multi-folder workspaces bound to boards.
- **Git worktrees** (`jettstui -w`) — run parallel agents on isolated branches.
- **Checkpoints and rollback** (`jettstui checkpoints`, `/rollback`) — filesystem snapshots before destructive edits.
- **Shell hooks** (`jettstui hooks`) and Python plugin hooks around tool and LLM calls.
- **Spec workflow** — Kiro-style requirements → design → tasks documents.
- **Background processes** with completion notifications.
- **Batch runner** — process prompt datasets in parallel and save trajectories.

### Messaging

- **Platforms** — Telegram, Discord, Slack, WhatsApp (bridge), WhatsApp Business Cloud, Signal, Matrix, Mattermost, Microsoft Teams, Google Chat, Email (IMAP/SMTP), SMS, iMessage (BlueBubbles), Home Assistant, IRC, LINE, ntfy, SimpleX, DingTalk, Feishu / Lark, WeCom, Weixin (WeChat), QQ Bot, Yuanbao, Photon, Raft, Microsoft Graph webhooks, Generic webhooks, OpenAI-compatible API server.
- **DM pairing** (`jettstui pairing`) — approve new users with one-time codes.
- **Profile routing** — send different chats to different profiles.
- **Voice notes, images, and files** in and out; streaming edits where the platform supports them.
- **Telegram topics, Slack threads, and Discord threads** as separate sessions.
- **Service install** (`jettstui gateway install`) — run as a systemd/launchd/Windows service.

### Media

- **Image generation** — OpenAI, OpenAI Codex, OpenRouter, xAI, FAL, Krea, DeepInfra.
- **Video generation and analysis**, **vision**, and **voice mode** (push-to-talk in the TUI).
- **Text-to-speech** (Edge TTS free tier, OpenAI, ElevenLabs, and more) and **speech-to-text** (local Whisper or cloud).
- **Spotify** playback and library control.

### Security

- **Command approvals** — dangerous terminal commands require confirmation; `jettstui approvals suggest` mines history into allowlists.
- **Egress firewall** (`jettstui egress`) — iron-proxy credential injection so secrets never enter the sandbox.
- **Secret sources** (`jettstui secrets`) — Bitwarden and 1Password.
- **Supply-chain audit** (`jettstui security audit`) — OSV.dev scan of the venv, plugins, and MCP servers.
- **Safe mode** (`--safe-mode`), `--ignore-user-config`, `--ignore-rules`, and per-platform tool restrictions.
- **Secret redaction** in logs and tool output; dashboard bound to loopback with session tokens.

### Customization & operations

- **Profiles** (`jettstui profile`, `-p <name>`) — fully isolated instances; export, import, and distribute them.
- **Skins** — studio, default, ares, mono, slate, daylight, warm-lightmode, poseidon, sisyphus, charizard, or your own YAML in `~/.jettstui/skins/`.
- **Pets** (`jettstui pets`) — animated companions in the TUI.
- **17 UI languages** — af, ar, de, en, es, fr, ga, hu, it, ja, ko, pt, ru, tr, uk, zh, zh-hant.
- **Plugins** (`jettstui plugins`) — tools, hooks, CLI commands, dashboard pages, providers, and platforms.
- **MCP client** (`jettstui mcp`) — stdio and HTTP servers with OAuth, plus a one-click catalog.
- **Diagnostics** — `jettstui doctor`, `status`, `logs`, `dump`, `debug share`, `insights`, `prompt-size`.
- **Backup and restore** (`jettstui backup`, `jettstui import`), **OpenClaw migration** (`jettstui claw migrate`), and **self-update** (`jettstui update`).
