# Tools & toolsets

Tools are grouped into toolsets. Pick them per platform with `jettstui tools`, per run with `-t web,terminal,file`, or in `config.yaml` under `tools.<platform>.enabled/disabled`.

## Toolsets

| Toolset | Description |
| --- | --- |
| `web` | Web research and content extraction tools |
| `search` | Web search only (no content extraction/scraping) |
| `x_search` | Search X (Twitter) posts and threads via xAI's built-in x_search Responses tool. Read-only public X discovery; use the xurl skill for authenticated X API reads and account actions. Available when xAI credentials are configured (SuperGrok OAuth or XAI_API_KEY). Off by default; enable in `jettstui tools` → X (Twitter) Search. |
| `vision` | Image analysis and vision tools |
| `video` | Video analysis and understanding tools (opt-in, not in default toolset) |
| `image_gen` | Creative generation tools (images) |
| `video_gen` | Video generation tools. Single ``video_generate`` tool covers text-to-video (prompt only) and image-to-video (prompt + image_url), plus reference-to-video. Provider-specific edit/extend workflows may appear as separate tools. Configure via ``jettstui tools`` → Video Generation. |
| `computer_use` | Background desktop control via cua-driver (macOS/Windows/Linux) — screenshots, mouse, keyboard, scroll, drag. Does NOT steal the user's cursor or keyboard focus. Works with any tool-capable model. |
| `terminal` | Terminal/command execution and process management tools |
| `skills` | Access, create, edit, and manage skill documents with specialized instructions and knowledge |
| `browser` | Browser automation for web interaction (navigate, click, type, scroll, iframes, hold-click) with web search for finding URLs |
| `cronjob` | Cronjob management tool - create, list, update, pause, resume, remove, and trigger scheduled tasks |
| `file` | File manipulation tools: read, write, patch (with fuzzy matching), and search (content + files) |
| `tts` | Text-to-speech: convert text to audio with Edge TTS (free), ElevenLabs, OpenAI, or xAI |
| `todo` | Task planning and tracking for multi-step work |
| `memory` | Persistent memory across sessions (personal notes + user profile) |
| `context_engine` | Runtime tools exposed by the active context engine |
| `session_search` | Search and recall past conversations with summarization |
| `project` | Desktop Projects — create/switch named workspaces (GUI sessions only) |
| `clarify` | Ask the user clarifying questions (multiple-choice or open-ended) |
| `code_execution` | Run Python scripts that call tools programmatically (reduces LLM round trips) |
| `delegation` | Spawn subagents with isolated context for complex subtasks |
| `homeassistant` | Home Assistant smart home control and monitoring |
| `kanban` | Kanban multi-agent coordination — only active when the agent is spawned by the kanban dispatcher (JETTSTUI_KANBAN_TASK env set). The dispatcher runs inside the gateway by default; see `kanban.dispatch_in_gateway` in config.yaml. Lets workers mark tasks done with structured handoffs, block for human input, heartbeat during long ops, comment on threads, attach files, and (for orchestrators) list, unblock, and fan out tasks. |
| `discord` | Discord read and participate tools (fetch messages, search members, create threads) |
| `discord_admin` | Discord server management (list channels/roles, pin messages, assign roles) |
| `yuanbao` | Yuanbao platform tools - group info, member queries, DM, stickers |
| `feishu_doc` | Read Feishu/Lark document content |
| `feishu_drive` | Feishu/Lark document comment operations (list, reply, add) |
| `spotify` | Native Spotify playback, search, playlist, album, and library tools |
| `debugging` | Debugging and troubleshooting toolkit |
| `safe` | Safe toolkit without terminal access |
| `coding` | Coding-focused toolset: files, terminal, search, web docs, skills, todo, delegate, vision, browser |

Platform presets: `jettstui-acp`, `jettstui-api-server`, `jettstui-cli`, `jettstui-cron`, `jettstui-telegram`, `jettstui-discord`, `jettstui-whatsapp`, `jettstui-slack`, `jettstui-signal`, `jettstui-bluebubbles`, `jettstui-homeassistant`, `jettstui-email`, `jettstui-mattermost`, `jettstui-matrix`, `jettstui-dingtalk`, `jettstui-feishu`, `jettstui-weixin`, `jettstui-qqbot`, `jettstui-wecom`, `jettstui-wecom-callback`, `jettstui-yuanbao`, `jettstui-sms`, `jettstui-webhook`, `jettstui-gateway`.

## Terminal backends

Local, Docker, SSH, Modal, Managed Modal, Daytona, Singularity / Apptainer — set `terminal.backend` in `config.yaml` or choose during `jettstui setup`.

## Related commands

- `jettstui tools list|enable|disable` — toolset management
- `jettstui computer-use install|status|doctor|permissions` — desktop control backend
- `jettstui lsp status|install|install-all` — language servers
- `jettstui prompt-size` — see how many bytes each tool schema costs
