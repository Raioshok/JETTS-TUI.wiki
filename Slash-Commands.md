# Slash commands

Type these inside a conversation. Every installed skill is also a command (`/<skill-name>`), and `quick_commands` in `config.yaml` add your own. **Where**: *Everywhere* = TUI, CLI, desktop, and messaging; *CLI/TUI* = terminal only; *Messaging* = chat platforms only.

## Session

| Command | Aliases | Where | Description |
| --- | --- | --- | --- |
| `/start` | — | Messaging | Acknowledge platform start pings without a reply |
| `/new [name]` | `/reset` | Everywhere | Start a new session (fresh session ID + history) |
| `/topic [off\|help\|session-id]` | — | Messaging | Enable or inspect Telegram DM topic sessions |
| `/clear` | — | CLI/TUI | Clear screen and start a new session |
| `/redraw` | — | CLI/TUI | Force a full UI repaint (recovers from terminal drift) |
| `/history` | — | CLI/TUI | Show conversation history |
| `/save` | — | CLI/TUI | Save the current conversation |
| `/retry` | — | Everywhere | Retry the last message (resend to agent) |
| `/prompt [initial text]` | `/compose` | CLI/TUI | Compose your next prompt in $EDITOR (markdown), then send it |
| `/undo [N]` | — | Everywhere | Back up N user turns and re-prompt (default 1) |
| `/title [name]` | — | Everywhere | Set a title for the current session |
| `/handoff <platform>` | — | CLI/TUI | Hand off this session to a messaging platform (Telegram, Discord, etc.) |
| `/branch [name]` | `/fork` | Everywhere | Branch the current session (explore a different path) |
| `/compress [here [N] \| focus topic \| --preview\|--dry-run]` | `/compact` | Everywhere | Compress conversation context (add 'here [N]' to keep recent N turns; --preview shows what would happen) |
| `/rollback [number]` | — | Everywhere | List or restore filesystem checkpoints |
| `/snapshot [create\|restore <id>\|prune]` | `/snap` | CLI/TUI | Create or restore state snapshots of JettsTUI config/state |
| `/stop` | — | Everywhere | Kill all running background processes |
| `/approve [session\|always]` | — | Messaging | Approve a pending dangerous command |
| `/deny [all] [reason]` | — | Messaging | Deny a pending dangerous command (optionally with a reason) |
| `/background <prompt>` | `/bg`, `/btw` | Everywhere | Run a prompt in the background |
| `/agents` | `/tasks` | Everywhere | Show active agents and running tasks |
| `/journey [list\|delete <id>\|edit <id>]` | `/learning`, `/memory-graph` | CLI/TUI | Open the learning journey timeline |
| `/queue <prompt>` | `/q` | Everywhere | Queue a prompt for the next turn (doesn't interrupt) |
| `/steer <prompt>` | — | Everywhere | Inject a message after the next tool call without interrupting |
| `/goal [text \| draft <text> \| show \| pause \| resume \| clear \| status \| wait <pid> \| unwait]` | — | Everywhere | Set a standing goal JettsTUI works on across turns until achieved |
| `/spec [list\|new <feature>\|quick <feature>\|status <name>\|approve <name> <stage>\|implement <name>]` | — | CLI/TUI | Create and approve a Kiro-style requirements/design/tasks spec |
| `/moa <prompt>` | — | Everywhere | Run one prompt through the default Mixture of Agents preset, then restore your model |
| `/subgoal [text \| remove N \| clear]` | — | Everywhere | Add or manage extra criteria on the active goal |
| `/status` | — | Everywhere | Show session, model, token, and context info |
| `/permissions` | `/perms` | Everywhere | Show current authority, work mode, approvals, and writable boundaries |
| `/review [unstaged\|staged\|all\|base <branch>\|commit <sha>]` | — | Everywhere | Review git changes without editing files |
| `/doctor [quick\|full]` | — | Everywhere | Run a quick JettsTUI setup and runtime health check |
| `/egress [status]` | — | Everywhere | Show Docker egress proxy status |
| `/context [all]` | `/ctx` | Everywhere | Show detailed context window view with usage gauge, category breakdown, compression stats, and throughput |
| `/sethome` | `/set-home` | Messaging | Set this chat as the home channel |
| `/resume [name]` | — | Everywhere | Resume a previously-named session |
| `/sessions` | — | Everywhere | Browse and resume previous sessions |
| `/restart` | — | Messaging | Gracefully restart the gateway after draining active runs |

## Configuration

| Command | Aliases | Where | Description |
| --- | --- | --- | --- |
| `/config` | — | CLI/TUI | Show current configuration |
| `/model [model] [--provider name] [--global\|--session] [--refresh]` | — | Everywhere | Switch model (session-scoped; --global to persist) |
| `/codex-runtime [auto\|codex_app_server]` | `/codex_runtime` | Everywhere | Toggle codex app-server runtime for OpenAI/Codex models |
| `/personality [name]` | — | Everywhere | Set a predefined personality |
| `/statusbar` | `/sb` | CLI/TUI | Toggle the context/model status bar |
| `/battery [on\|off\|status]` | — | CLI/TUI | Toggle a color-coded battery indicator in the status bar |
| `/timestamps [on\|off\|status]` | `/ts` | CLI/TUI | Toggle [HH:MM] timestamps on messages and /history |
| `/verbose` | — | CLI/TUI | Cycle tool progress display: off -> new -> all -> verbose -> log |
| `/focus [on\|off\|status]` | — | CLI/TUI | Toggle focus view — show only your prompt and the final response |
| `/footer [on\|off\|status]` | — | Everywhere | Toggle gateway runtime-metadata footer on final replies |
| `/yolo` | — | Everywhere | Toggle YOLO mode (skip all dangerous command approvals) |
| `/approvals [manual\|smart\|off]` | — | Everywhere | Show or set the persistent dangerous-command approval mode |
| `/mode [default\|plan\|accept-edits]` | — | CLI/TUI | Switch session work mode: default, plan, or accept-edits |
| `/reasoning [level\|show\|hide\|full\|clamp] [--global]` | — | Everywhere | Manage reasoning effort and display |
| `/fast [normal\|fast\|status] [--global]` | — | Everywhere | Toggle fast mode — OpenAI Priority Processing / Anthropic Fast Mode (Normal/Fast) |
| `/skin [name]` | — | CLI/TUI | Show or change the display skin/theme |
| `/indicator [kaomoji\|emoji\|unicode\|ascii]` | — | CLI/TUI | Pick the TUI busy-indicator style |
| `/voice [on\|off\|tts\|status]` | — | Everywhere | Toggle voice mode |
| `/busy [queue\|steer\|interrupt\|status]` | — | CLI/TUI | Control what Enter does while JettsTUI is working |

## Tools & Skills

| Command | Aliases | Where | Description |
| --- | --- | --- | --- |
| `/tools [list\|disable\|enable] [name...]` | — | CLI/TUI | Manage tools: /tools [list\|disable\|enable] [name...] |
| `/toolsets` | — | CLI/TUI | List available toolsets |
| `/skills` | — | CLI/TUI | Search, install, inspect, or manage skills |
| `/memory [pending\|approve\|reject\|approval] [id\|on\|off]` | — | Everywhere | Review pending memory writes / toggle the approval gate |
| `/bundles` | — | Everywhere | List skill bundles (aliases /<name> for multiple skills) |
| `/pet [toggle\|list\|scale <n>\|<slug>]` | — | CLI/TUI | Toggle or adopt a petdex mascot (/pet, /pet list, /pet <slug>) |
| `/hatch [description]` | `/generate-pet` | CLI/TUI | Generate a new petdex pet from a description |
| `/learn <what to learn from>` | — | Everywhere | Learn a reusable skill from anything you describe (dirs, URLs, this chat, notes) |
| `/brain [init\|status\|capture\|sync\|improve\|doctor\|open] ...` | — | CLI/TUI | Create and maintain an Obsidian project brain |
| `/init [notes]` | — | Everywhere | Generate or update AGENTS.md project instructions from a repo scan |
| `/cron [subcommand]` | — | CLI/TUI | Manage scheduled tasks |
| `/suggestions [accept\|dismiss N \| catalog]` | `/suggest` | Everywhere | Review suggested automations (accept/dismiss) |
| `/blueprint [name] [slot=value ...]` | `/bp` | Everywhere | Set up an automation from a blueprint template |
| `/curator [subcommand]` | — | Everywhere | Background skill maintenance (status, run, pin, archive, list-archived) |
| `/kanban [subcommand]` | — | Everywhere | Multi-profile collaboration board (tasks, links, comments) |
| `/reload` | — | CLI/TUI | Reload .env variables into the running session |
| `/reload-mcp` | `/reload_mcp` | Everywhere | Reload MCP servers from config |
| `/reload-skills` | `/reload_skills` | Everywhere | Re-scan ~/.jettstui/skills/ for newly installed or removed skills |
| `/browser [connect\|disconnect\|status]` | — | CLI/TUI | Connect browser tools to your live Chromium-family browser via CDP |
| `/plugins` | — | CLI/TUI | List installed plugins and their status |

## Info

| Command | Aliases | Where | Description |
| --- | --- | --- | --- |
| `/whoami` | — | Everywhere | Show your slash command access (admin / user) |
| `/profile` | — | Everywhere | Show active profile name and home directory |
| `/diff [staged\|all\|session] [--stat] [path...]` | — | Everywhere | Show git changes in the working directory |
| `/commands [page]` | — | Messaging | Browse all commands and skills (paginated) |
| `/help` | — | Everywhere | Show available commands |
| `/usage [reset [--force]]` | — | Everywhere | Show token usage and rate limits; `reset` redeems a banked Codex limit reset |
| `/insights [days]` | — | Everywhere | Show usage insights and analytics |
| `/platforms` | `/gateway` | CLI/TUI | Show gateway/messaging platform status |
| `/platform <pause\|resume\|list> [name]` | — | Messaging | Pause, resume, or list a failing gateway platform |
| `/copy [number]` | — | CLI/TUI | Copy the last assistant response to clipboard |
| `/paste` | — | CLI/TUI | Attach clipboard image from your clipboard |
| `/image <path>` | — | CLI/TUI | Attach a local image file for your next prompt |
| `/update` | — | Everywhere | Update JettsTUI to the latest version |
| `/version` | `/v` | Everywhere | Show JettsTUI version |
| `/debug [local]` | — | Everywhere | Upload debug report (system info + logs) and get shareable links |

## Exit

| Command | Aliases | Where | Description |
| --- | --- | --- | --- |
| `/quit [--delete]` | `/exit` | CLI/TUI | Exit the CLI (use --delete to also remove session history) |
