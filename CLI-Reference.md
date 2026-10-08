# CLI reference

Run `jettstui <command> --help` for the authoritative help text. Running `jettstui` with no command opens the TUI.

## Global flags

| Flag | Description |
| --- | --- |
| `--version, -V` | Show version and exit |
| `-z, --oneshot` | One-shot mode: send a single prompt and print ONLY the final response text to stdout. No banner, no spinner, no tool previews, no session_id line. Tools, memory, rules, and AGENTS.md in the CWD are loaded as normal; approvals are auto-bypassed. Intended for scripts / pipes. |
| `--usage-file` | One-shot mode only: after the run, write a JSON usage report (estimated cost, token counts, model, api_calls) to PATH. The report is written even when the run fails, so pipelines can always account for spend. No effect outside -z/--oneshot. |
| `-m, --model` | Model override for this invocation (e.g. anthropic/claude-sonnet-4.6). Applies to -z/--oneshot and the terminal UI. Also settable via JETTSTUI_INFERENCE_MODEL env var. |
| `--provider` | Provider override for this invocation (e.g. openrouter, anthropic). Applies to -z/--oneshot and the terminal UI. The persistent provider lives in config.yaml under model.provider — use `jettstui setup` or edit the file to change it. |
| `-t, --toolsets` | Comma-separated toolsets to enable for this invocation. Applies to -z/--oneshot and the terminal UI. |
| `--resume, -r` | Resume a previous session by ID or title |
| `--no-restore-cwd` | Don't cd into a resumed session's recorded working directory. |
| `--continue, -c` | Resume a session by name, or the most recent if no name given |
| `--worktree, -w` | Run in an isolated git worktree (for parallel agents) |
| `--accept-hooks` | Auto-approve any unseen shell hooks declared in config.yaml without a TTY prompt.  Equivalent to JETTSTUI_ACCEPT_HOOKS=1 or hooks_auto_accept: true in config.yaml.  Use on CI / headless runs that can't prompt. |
| `--skills, -s` | Preload one or more skills for the session (repeat flag or comma-separate) |
| `--yolo` | Bypass all dangerous command approval prompts (use at your own risk) |
| `--pass-session-id` | Include the session ID in the agent's system prompt |
| `--ignore-user-config` | Ignore ~/.jettstui/config.yaml and fall back to built-in defaults (credentials in .env are still loaded) |
| `--ignore-rules` | Skip auto-injection of AGENTS.md, SOUL.md, .cursorrules, memory, and preloaded skills |
| `--safe-mode` | Troubleshooting mode: disable ALL customizations — user config, AGENTS.md/memory injection, plugins, and MCP servers (implies --ignore-user-config and --ignore-rules) |
| `--tui` | Launch the terminal UI (default; retained for compatibility) |
| `--dev` | Run TUI TypeScript sources via tsx (skip dist build) |
| `-p, --profile <name>` | Run against a named profile (isolated config, memory, sessions). |

## Command index

| Command | Subcommands | Description |
| --- | --- | --- |
| `jettstui chat` | — | Interactive chat with the agent |
| `jettstui model` | — | Select default model and provider |
| `jettstui moa` | `list`, `configure`, `delete` | Configure Mixture of Agents provider/model slots |
| `jettstui fallback` | `list`, `add`, `remove`, `clear` | Manage fallback providers (tried when the primary model fails) |
| `jettstui secrets` | `bitwarden`, `onepassword` | Manage external secret sources (Bitwarden, 1Password) |
| `jettstui egress` | `install`, `setup`, `start`, `stop`, `restart`, `reload`, `status`, `disable`, `config` | Manage the iron-proxy egress credential-injection firewall |
| `jettstui migrate` | `xai` | Migrate configuration for retired models or deprecated settings |
| `jettstui gateway` | `run`, `start`, `stop`, `restart`, `status`, `install`, `uninstall`, `list`, `setup`, `migrate-legacy`, `enroll` | Messaging gateway management |
| `jettstui proxy` | `start`, `status`, `providers` | Local OpenAI-compatible proxy to OAuth providers |
| `jettstui lsp` | `status`, `list`, `install`, `install-all`, `restart`, `which` | Language Server Protocol management |
| `jettstui setup` | — | Interactive setup wizard |
| `jettstui whatsapp` | — | Set up WhatsApp integration |
| `jettstui whatsapp-cloud` | — | Set up WhatsApp Business Cloud API integration |
| `jettstui slack` | `manifest` | Slack integration helpers (manifest generation, etc.) |
| `jettstui send` | — | Send a message to a configured platform (scripts, cron jobs, CI). |
| `jettstui logout` | — | Clear authentication for an inference provider |
| `jettstui auth` | `add`, `list`, `remove`, `reset`, `status`, `logout`, `spotify` | Manage pooled provider credentials |
| `jettstui status` | — | Show status of all components |
| `jettstui cron` | `list`, `create`, `edit`, `pause`, `resume`, `run`, `remove`, `status`, `runs`, `tick` | Cron job management |
| `jettstui webhook` | `subscribe`, `list`, `remove`, `test` | Manage dynamic webhook subscriptions |
| `jettstui kanban` | `init`, `boards`, `create`, `swarm`, `list`, `show`, `assign`, `set-model`, `reclaim`, `reassign`, `diagnostics`, `link`, `unlink`, `claim`, `comment`, `attach`, `attachments`, `attach-rm`, `complete`, `edit`, `block`, `schedule`, `unblock`, `promote`, `archive`, `tail`, `dispatch`, `daemon`, `watch`, `stats`, `notify-subscribe`, `notify-list`, `notify-unsubscribe`, `log`, `runs`, `heartbeat`, `assignees`, `context`, `specify`, `decompose`, `gc`, `repair` | Multi-profile collaboration board (tasks, links, comments) |
| `jettstui project` | `create`, `list`, `show`, `add-folder`, `remove-folder`, `rename`, `set-primary`, `use`, `archive`, `restore`, `bind-board` | Manage projects (named, multi-folder workspaces) |
| `jettstui hooks` | `list`, `test`, `revoke`, `doctor` | Inspect and manage shell-script hooks |
| `jettstui doctor` | — | Check configuration and dependencies |
| `jettstui security` | `audit` | Supply-chain audit (OSV.dev) for venv, plugins, and MCP servers |
| `jettstui approvals` | `suggest` | Approval-prompt tools (mine history into allowlist proposals) |
| `jettstui dump` | — | Dump setup summary for support/debugging |
| `jettstui debug` | `share`, `delete` | Debug tools — upload logs and system info for support |
| `jettstui backup` | — | Back up JettsTUI home directory to a zip file |
| `jettstui checkpoints` | `status`, `list`, `prune`, `clear`, `clear-legacy` | Inspect / prune / clear ~/.jettstui/checkpoints/ |
| `jettstui import` | — | Restore a JettsTUI backup from a zip file |
| `jettstui config` | `show`, `edit`, `get`, `set`, `unset`, `path`, `env-path`, `check`, `migrate` | View and edit configuration |
| `jettstui skin` | `list`, `use`, `set` | List, switch, and tweak skins |
| `jettstui brain` | `init`, `status`, `doctor`, `capture`, `prompt`, `open` | Create and maintain an Obsidian project brain |
| `jettstui console` | — | Open the safe JettsTUI command console |
| `jettstui pairing` | `list`, `approve`, `revoke`, `clear-pending` | Manage DM pairing codes for user authorization |
| `jettstui skills` | `browse`, `search`, `install`, `inspect`, `list`, `check`, `update`, `audit`, `uninstall`, `reset`, `list-modified`, `diff`, `opt-out`, `opt-in`, `repair-official`, `publish`, `snapshot`, `tap`, `config` | Search, install, configure, and manage skills |
| `jettstui bundles` | `list`, `show`, `create`, `delete`, `reload` | Create, list, and manage skill bundles (aliases for multiple skills) |
| `jettstui plugins` | `install`, `update`, `remove`, `list`, `enable`, `disable` | Manage plugins — install, update, remove, list |
| `jettstui curator` | `status`, `usage`, `run`, `pause`, `resume`, `pin`, `unpin`, `list-unmanaged`, `adopt`, `restore`, `list-archived`, `archive`, `prune`, `backup`, `rollback` | Background skill maintenance (curator) — status, run, pause, pin |
| `jettstui pets` | `list`, `install`, `select`, `show`, `off`, `scale`, `remove`, `doctor` | Browse, install, and select petdex animated pets |
| `jettstui journey` (`learning`, `memory-graph`) | `list`, `delete`, `edit` | Timeline of learned skills + memories over time |
| `jettstui memory` | `setup`, `status`, `off`, `reset` | Configure external memory provider |
| `jettstui tools` | `list`, `disable`, `enable`, `post-setup` | Configure which tools are enabled per platform |
| `jettstui computer-use` | `install`, `status`, `doctor`, `permissions` | Manage the Computer Use (cua-driver) backend (macOS/Windows/Linux) |
| `jettstui mcp` | `serve`, `add`, `remove`, `list`, `test`, `configure`, `login`, `reauth`, `picker`, `catalog`, `install` | Manage MCP servers and run JettsTUI as an MCP server |
| `jettstui sessions` | `list`, `export`, `delete`, `prune`, `archive`, `optimize`, `optimize-storage`, `repair`, `recover`, `stats`, `rename`, `retitle-skills`, `browse` | Manage session history (list, rename, export, prune, delete) |
| `jettstui insights` | — | Show usage insights and analytics |
| `jettstui claw` | `migrate`, `cleanup` | OpenClaw migration tools |
| `jettstui version` | — | Show version information |
| `jettstui update` | — | Update JettsTUI Agent to the latest version |
| `jettstui uninstall` | — | Uninstall JettsTUI Agent |
| `jettstui acp` | — | Run JettsTUI Agent as an ACP (Agent Client Protocol) server |
| `jettstui profile` | `list`, `use`, `create`, `delete`, `describe`, `show`, `alias`, `rename`, `export`, `import`, `install`, `update`, `info` | Manage profiles — multiple isolated JettsTUI instances |
| `jettstui completion` | — | Print shell completion script (bash, zsh, or fish) |
| `jettstui dashboard` | — | Start the web UI dashboard |
| `jettstui serve` | — | Start the JettsTUI backend server (headless; powers the desktop app and remote backends) |
| `jettstui desktop` (`gui`) | — | Build and launch the native desktop app |
| `jettstui logs` | — | View and filter JettsTUI log files |
| `jettstui prompt-size` | — | Show a byte breakdown of the system prompt + tool schemas |

## `jettstui chat`

Interactive chat with the agent

| Flag | Description |
| --- | --- |
| `-q, --query` | Single query (non-interactive mode) |
| `--image` | Optional local image path to attach to a single query |
| `-m, --model` | Model to use (e.g., anthropic/claude-sonnet-4) |
| `-t, --toolsets` | Comma-separated toolsets to enable |
| `-s, --skills` | Preload one or more skills for the session (repeat flag or comma-separate) |
| `--provider` | Inference provider (default: auto). Built-in or a user-defined name from `providers:` in config.yaml. |
| `-v, --verbose` | Verbose output |
| `-Q, --quiet` | Quiet mode for programmatic use: suppress banner, spinner, and tool previews. Only output the final response and session info. |
| `--resume, -r` | Resume a previous session by ID (shown on exit) |
| `--no-restore-cwd` | Don't cd into a resumed session's recorded working directory. |
| `--continue, -c` | Resume a session by name, or the most recent if no name given |
| `--worktree, -w` | Run in an isolated git worktree (for parallel agents on the same repo) |
| `--accept-hooks` | Auto-approve any unseen shell hooks declared in config.yaml without a TTY prompt (see also JETTSTUI_ACCEPT_HOOKS env var and hooks_auto_accept: in config.yaml). |
| `--checkpoints` | Enable filesystem checkpoints before destructive file operations (use /rollback to restore) |
| `--max-turns` | Maximum tool-calling iterations per conversation turn (default: 500, or agent.max_turns in config) |
| `--yolo` | Bypass all dangerous command approval prompts (use at your own risk) |
| `--pass-session-id` | Include the session ID in the agent's system prompt |
| `--ignore-user-config` | Ignore ~/.jettstui/config.yaml and fall back to built-in defaults (credentials in .env are still loaded). Useful for isolated CI runs, reproduction, and third-party integrations. |
| `--ignore-rules` | Skip auto-injection of AGENTS.md, SOUL.md, .cursorrules, memory, and preloaded skills. Combine with --ignore-user-config for a fully isolated run. |
| `--safe-mode` | Troubleshooting mode: disable ALL customizations — user config, AGENTS.md/memory injection, plugins, and MCP servers (implies --ignore-user-config and --ignore-rules). Use to isolate whether a problem comes from your setup or from JettsTUI itself. |
| `--source` | Session source tag for filtering (default: cli). Use 'tool' for third-party integrations that should not appear in user session lists. |
| `--tui` | Launch the terminal UI (default; retained for compatibility) |
| `--dev` | Run TUI TypeScript sources via tsx (skip dist build) |

## `jettstui model`

Select default model and provider

| Flag | Description |
| --- | --- |
| `--refresh` | Wipe the model picker disk cache and re-fetch every provider's live /v1/models list. |

## `jettstui moa`

Configure Mixture of Agents provider/model slots

| Subcommand | Description |
| --- | --- |
| `list` | Show current MoA model slots |
| `configure` | Interactively pick MoA models |
| `delete` | Delete a MoA preset |

## `jettstui fallback`

Manage fallback providers (tried when the primary model fails)

| Subcommand | Description |
| --- | --- |
| `list` | Show the current fallback chain (default when no subcommand) |
| `add` | Pick a provider + model (same picker as `jettstui model`) and append to the chain |
| `remove` | Pick an entry to delete from the chain |
| `clear` | Remove all fallback entries |

## `jettstui secrets`

Manage external secret sources (Bitwarden, 1Password)

| Subcommand | Description |
| --- | --- |
| `bitwarden` | Bitwarden Secrets Manager integration |
| `onepassword` | 1Password (op:// references) integration |

## `jettstui egress`

Manage the iron-proxy egress credential-injection firewall

| Subcommand | Description |
| --- | --- |
| `install` | Download iron-proxy binary (v0.39.0) |
| `setup` | Interactive wizard: install + CA + mint tokens + write config |
| `start` | Start the managed iron-proxy |
| `stop` | Stop the managed iron-proxy |
| `restart` | Restart the managed iron-proxy (stop if running, then start) |
| `reload` | Hot-reload the running daemon's ruleset from proxy.yaml (management API — no restart, no dropped connections) |
| `status` | Show proxy state and mappings |
| `disable` | Turn off the proxy integration |
| `config` | Print the generated proxy.yaml path |

## `jettstui migrate`

Migrate configuration for retired models or deprecated settings

| Subcommand | Description |
| --- | --- |
| `xai` | Migrate xAI models scheduled for retirement on May 15, 2026 |

## `jettstui gateway`

Messaging gateway management

| Subcommand | Description |
| --- | --- |
| `run` | Run gateway in foreground (recommended for WSL, Docker, Termux) |
| `start` | Start the installed systemd/launchd background service |
| `stop` | Stop gateway service |
| `restart` | Restart gateway service |
| `status` | Show gateway status |
| `install` | Install gateway as a systemd/launchd background service |
| `uninstall` | Uninstall gateway service |
| `list` | List all profiles and their gateway status |
| `setup` | Configure messaging platforms |
| `migrate-legacy` | Remove legacy jettstui.service units from pre-rename installs |
| `enroll` | Enroll this gateway with a relay connector (writes relay auth creds to .env) |

| Flag | Description |
| --- | --- |
| `--accept-hooks` | Auto-approve unseen shell hooks without a TTY prompt (equivalent to JETTSTUI_ACCEPT_HOOKS=1 / hooks_auto_accept: true). |

## `jettstui proxy`

Local OpenAI-compatible proxy to OAuth providers

| Subcommand | Description |
| --- | --- |
| `start` | Run the proxy in the foreground |
| `status` | Show which proxy upstreams are ready |
| `providers` | List available proxy upstream providers |

## `jettstui lsp`

Language Server Protocol management

| Subcommand | Description |
| --- | --- |
| `status` | Show LSP service status |
| `list` | List supported language servers |
| `install` | Install a server binary |
| `install-all` | Install every server with a known auto-install recipe |
| `restart` | Tear down running LSP clients (next edit re-spawns) |
| `which` | Print binary path for a server |

## `jettstui setup`

Interactive setup wizard

| Flag | Description |
| --- | --- |
| `--non-interactive` | Non-interactive mode (use defaults/env vars) |
| `--reset` | Reset configuration to defaults |
| `--reconfigure` | (Default on existing installs.) Re-run the full wizard, showing current values as defaults. Kept for backwards compatibility — a bare 'jettstui setup' now does this. |
| `--quick` | On existing installs: only prompt for items that are missing or unset, instead of running the full reconfigure wizard. |

## `jettstui whatsapp`

Set up WhatsApp integration

## `jettstui whatsapp-cloud`

Set up WhatsApp Business Cloud API integration

## `jettstui slack`

Slack integration helpers (manifest generation, etc.)

| Subcommand | Description |
| --- | --- |
| `manifest` | Print or write a Slack app manifest with every gateway command registered as a native slash (/btw, /stop, /model, ...) |

## `jettstui send`

Send a message to a configured platform (scripts, cron jobs, CI).

| Flag | Description |
| --- | --- |
| `-t, --to` | Delivery target. Format: 'platform' (home channel), 'platform:chat_id', 'platform:chat_id:thread_id', or 'platform:#channel-name'. Examples: telegram, telegram:-1001234567890:17585, discord:#ops, slack:C0123ABCD, signal:+15551234567. |
| `-f, --file` | Read message body from PATH (text only). Use '-' to force stdin. To send an image/document as an attachment, use MEDIA:<path> in the message text instead. |
| `-s, --subject` | Prepend a subject/header line before the message body. |
| `-l, --list` | List available targets. Optional positional filter: `jettstui send --list telegram`. |
| `-q, --quiet` | Suppress stdout on success (exit code only). |
| `--json` | Emit raw JSON result instead of human-readable output. |

## `jettstui logout`

Clear authentication for an inference provider

| Flag | Description |
| --- | --- |
| `--provider` | Provider to log out from (default: active provider) |

## `jettstui auth`

Manage pooled provider credentials

| Subcommand | Description |
| --- | --- |
| `add` | Add a pooled credential |
| `list` | List pooled credentials |
| `remove` | Remove a pooled credential by index, id, or label |
| `reset` | Clear exhaustion status for all credentials for a provider |
| `status` | Show auth status for a provider |
| `logout` | Log out a provider and clear stored auth state |
| `spotify` | Authenticate JettsTUI with Spotify via PKCE |

## `jettstui status`

Show status of all components

| Flag | Description |
| --- | --- |
| `--all` | Show all details (redacted for sharing) |
| `--deep` | Run deep checks (may take longer) |

## `jettstui cron`

Cron job management

| Subcommand | Description |
| --- | --- |
| `list` | List scheduled jobs |
| `create` | Create a scheduled job |
| `edit` | Edit an existing scheduled job |
| `pause` | Pause a scheduled job |
| `resume` | Resume a paused job |
| `run` | Run a job on the next scheduler tick |
| `remove` | Remove a scheduled job |
| `status` | Check if cron scheduler is running |
| `runs` | Show durable execution attempts |
| `tick` | Run due jobs once and exit |

| Flag | Description |
| --- | --- |
| `--accept-hooks` | Auto-approve unseen shell hooks without a TTY prompt (equivalent to JETTSTUI_ACCEPT_HOOKS=1 / hooks_auto_accept: true). |

## `jettstui webhook`

Manage dynamic webhook subscriptions

| Subcommand | Description |
| --- | --- |
| `subscribe` | Create a webhook subscription |
| `list` | List all dynamic subscriptions |
| `remove` | Remove a subscription |
| `test` | Send a test POST to a webhook route |

## `jettstui kanban`

Multi-profile collaboration board (tasks, links, comments)

| Subcommand | Description |
| --- | --- |
| `init` | Create kanban.db if missing (idempotent) |
| `boards` | Manage kanban boards (one board per project / workstream) |
| `create` | Create a new task |
| `swarm` | Create a Kanban Swarm v1 graph (parallel workers → verifier → synthesizer) |
| `list` | List tasks |
| `show` | Show a task with comments + events |
| `assign` | Assign or reassign a task |
| `set-model` | Set or clear a task's model/provider override (takes effect on the next dispatch) |
| `reclaim` | Release an active worker claim on a running task |
| `reassign` | Reassign a task to a different profile, optionally reclaiming first |
| `diagnostics` | List active diagnostics on the current board |
| `link` | Add a parent->child dependency |
| `unlink` | Remove a parent->child dependency |
| `claim` | Atomically claim a ready task (prints resolved workspace path) |
| `comment` | Append a comment |
| `attach` | Attach a local file to a task |
| `attachments` | List a task's attachments |
| `attach-rm` | Delete an attachment by id |
| `complete` | Mark one or more tasks done |
| `edit` | Edit recovery fields on an already-completed task |
| `block` | Mark one or more tasks blocked |
| `schedule` | Park one or more tasks in Scheduled (waiting on time, not human input) |
| `unblock` | Return blocked/scheduled tasks to ready, or todo while parents remain open |
| `promote` | Manually move one or more todo/blocked tasks to ready (recovery path) |
| `archive` | Archive one or more tasks |
| `tail` | Follow a task's event stream |
| `dispatch` | One dispatcher pass: reclaim stale, promote ready, spawn workers |
| `daemon` | DEPRECATED — dispatcher now runs in the gateway. Use `jettstui gateway start`. |
| `watch` | Live-stream task_events to the terminal (Ctrl+C to exit) |
| `stats` | Per-status + per-assignee counts + oldest-ready age |
| `notify-subscribe` | Subscribe a gateway source to a task's terminal events (used by /kanban subscribe in the gateway adapter) |
| `notify-list` | List notification subscriptions (optionally for a single task) |
| `notify-unsubscribe` | Remove a gateway subscription from a task |
| `log` | Print the worker log for a task (from <kanban-root>/kanban/logs/) |
| `runs` | Show attempt history for a task (one row per run: profile, outcome, elapsed, summary) |
| `heartbeat` | Emit a heartbeat event for a running task (worker liveness signal) |
| `assignees` | List known profiles + per-profile task counts (union of ~/.jettstui/profiles/ and current assignees on the board) |
| `context` | Print the full context a worker sees for a task (title + body + parent results + comments). |
| `specify` | Flesh out a triage-column task into a concrete spec (title + body) and promote it to todo. Uses the auxiliary LLM configured under auxiliary.triage_specifier. |
| `decompose` | Decompose a triage-column task into a graph of child tasks routed to specialist profiles by description. Falls back to specify-style single-task promotion when the task doesn't benefit from fan-out. Uses auxiliary.kanban_decomposer. |
| `gc` | Garbage-collect archived-task workspaces, old events, and old logs |
| `repair` | Check kanban.db integrity and auto-repair index-only corruption |

| Flag | Description |
| --- | --- |
| `--board` | Board slug to operate on. Defaults to the current board (set via `jettstui kanban boards switch <slug>` or the JETTSTUI_KANBAN_BOARD env var). Use `jettstui kanban boards list` to see all boards. |

## `jettstui project`

Manage projects (named, multi-folder workspaces)

| Subcommand | Description |
| --- | --- |
| `create` | Create a new project |
| `list` | List projects |
| `show` | Show a project's details |
| `add-folder` | Add a folder to a project |
| `remove-folder` | Remove a folder from a project |
| `rename` | Rename a project |
| `set-primary` | Set the primary folder |
| `use` | Set the active project |
| `archive` | Archive a project |
| `restore` | Restore an archived project |
| `bind-board` | Bind a kanban board to a project |

## `jettstui hooks`

Inspect and manage shell-script hooks

| Subcommand | Description |
| --- | --- |
| `list` | List configured hooks with matcher, timeout, and consent status |
| `test` | Fire every hook matching <event> against a synthetic payload |
| `revoke` | Remove a command's allowlist entries (takes effect on next restart) |
| `doctor` | Check each configured hook: exec bit, allowlist, mtime drift, JSON validity, and synthetic run timing |

## `jettstui doctor`

Check configuration and dependencies

| Flag | Description |
| --- | --- |
| `--fix` | Attempt to fix issues automatically |
| `--ack` | Acknowledge a security advisory by ID and exit. After ack, the advisory will no longer trigger startup banners. Run `jettstui doctor` first to see active advisories and their IDs. |

## `jettstui security`

Supply-chain audit (OSV.dev) for venv, plugins, and MCP servers

| Subcommand | Description |
| --- | --- |
| `audit` | Run a one-shot supply-chain audit |

## `jettstui approvals`

Approval-prompt tools (mine history into allowlist proposals)

| Subcommand | Description |
| --- | --- |
| `suggest` | Propose command_allowlist entries from past approvals |

## `jettstui dump`

Dump setup summary for support/debugging

| Flag | Description |
| --- | --- |
| `--show-keys` | Show redacted API key prefixes (first/last 4 chars) instead of just set/not set |

## `jettstui debug`

Debug tools — upload logs and system info for support

| Subcommand | Description |
| --- | --- |
| `share` | Upload debug report to a paste service and print a shareable URL |
| `delete` | Delete a paste uploaded by 'jettstui debug share' |

## `jettstui backup`

Back up JettsTUI home directory to a zip file

| Flag | Description |
| --- | --- |
| `-o, --output` | Output path for the zip file (default: ~/jettstui-backup-<timestamp>.zip) |
| `-q, --quick` | Quick snapshot: only critical state files (config, state.db, .env, auth, cron) |
| `-l, --label` | Label for the snapshot (only used with --quick) |

## `jettstui checkpoints`

Inspect / prune / clear ~/.jettstui/checkpoints/

| Subcommand | Description |
| --- | --- |
| `status` | Show total size, project count, and per-project breakdown |
| `list` | Alias for 'status' |
| `prune` | Delete orphan/stale checkpoints and GC the store |
| `clear` | Delete the entire checkpoint base (all /rollback history) |
| `clear-legacy` | Delete only the legacy-<ts>/ archives from v1 migration |

## `jettstui import`

Restore a JettsTUI backup from a zip file

| Flag | Description |
| --- | --- |
| `--force, -f` | Overwrite existing files without confirmation |

## `jettstui config`

View and edit configuration

| Subcommand | Description |
| --- | --- |
| `show` | Show current configuration |
| `edit` | Open config file in editor |
| `get` | Print a resolved configuration value |
| `set` | Set a configuration value |
| `unset` | Remove a configuration value |
| `path` | Print config file path |
| `env-path` | Print .env file path |
| `check` | Check for missing/outdated config |
| `migrate` | Update config with new options |

## `jettstui skin`

List, switch, and tweak skins

| Subcommand | Description |
| --- | --- |
| `list` | List available skins |
| `use` | Switch the active skin |
| `set` | Set one color of the active skin (e.g. `skin set ui_tool '#00FFFF'`) |

## `jettstui brain`

Create and maintain an Obsidian project brain

| Subcommand | Description |
| --- | --- |
| `init` | Create or safely upgrade the vault |
| `status` | Show vault health and capture counts |
| `doctor` | Check structure and unresolved wikilinks |
| `capture` | Append a fast capture to the inbox |
| `prompt` | Print the agent prompt for scripted sync/review |
| `open` | Open Dashboard.md through the official Obsidian CLI |

## `jettstui console`

Open the safe JettsTUI command console

## `jettstui pairing`

Manage DM pairing codes for user authorization

| Subcommand | Description |
| --- | --- |
| `list` | Show pending + approved users |
| `approve` | Approve a pairing code |
| `revoke` | Revoke user access |
| `clear-pending` | Clear all pending codes |

## `jettstui skills`

Search, install, configure, and manage skills

| Subcommand | Description |
| --- | --- |
| `browse` | Browse all available skills (paginated) |
| `search` | Search skill registries |
| `install` | Install a skill |
| `inspect` | Preview a skill without installing |
| `list` | List installed skills |
| `check` | Check installed hub skills for updates |
| `update` | Update installed hub skills |
| `audit` | Re-scan installed hub skills |
| `uninstall` | Remove a hub-installed skill |
| `reset` | Reset a bundled skill — clears 'user-modified' tracking so updates work again |
| `list-modified` | List bundled skills you've edited (which `jettstui update` keeps) |
| `diff` | Show how your copy of a bundled skill differs from the stock version |
| `opt-out` | Stop bundled skills from being seeded into this profile |
| `opt-in` | Re-enable bundled-skill seeding (undo opt-out) |
| `repair-official` | Backfill or restore official optional skills from repo source |
| `publish` | Publish a skill to a registry |
| `snapshot` | Export/import skill configurations |
| `tap` | Manage skill sources |
| `config` | Interactive skill configuration — enable/disable individual skills |

## `jettstui bundles`

Create, list, and manage skill bundles (aliases for multiple skills)

| Subcommand | Description |
| --- | --- |
| `list` | List installed skill bundles |
| `show` | Show one bundle's contents |
| `create` | Create a new skill bundle |
| `delete` | Delete a skill bundle |
| `reload` | Re-scan the bundles directory and report changes |

## `jettstui plugins`

Manage plugins — install, update, remove, list

| Subcommand | Description |
| --- | --- |
| `install` | Install a plugin from a Git URL or owner/repo |
| `update` | Pull latest changes for an installed plugin |
| `remove` | Remove an installed plugin |
| `list` | List installed plugins |
| `enable` | Enable a disabled plugin |
| `disable` | Disable a plugin without removing it |

## `jettstui curator`

Background skill maintenance (curator) — status, run, pause, pin

| Subcommand | Description |
| --- | --- |
| `status` | Show curator status and skill stats |
| `usage` | Show usage telemetry for ALL skills (built-in, hub, agent) with provenance |
| `run` | Trigger a curator review now |
| `pause` | Pause the curator until resumed |
| `resume` | Resume a paused curator |
| `pin` | Pin a skill so the curator never auto-transitions it |
| `unpin` | Unpin a skill |
| `list-unmanaged` | List curation-eligible skills with no provenance marker |
| `adopt` | Hand unmanaged skills to the curator (provenance is a user declaration) |
| `restore` | Restore an archived skill |
| `list-archived` | List archived skills |
| `archive` | Manually archive a skill (move to .archive/, excluded from prompt) |
| `prune` | Bulk-archive curator-managed skills idle for >= N days (default 90) |
| `backup` | Take a manual tar.gz snapshot of ~/.jettstui/skills/ (curator also does this automatically before every real run) |
| `rollback` | Restore ~/.jettstui/skills/ from a curator snapshot (defaults to the newest) |

## `jettstui pets`

Browse, install, and select petdex animated pets

| Subcommand | Description |
| --- | --- |
| `list` | Browse the petdex gallery |
| `install` | Install a pet from the gallery |
| `select` | Set the active pet (writes display.pet.*) |
| `show` | Animate the active pet in the terminal |
| `off` | Disable the pet display |
| `scale` | Resize the pet everywhere (display.pet.scale) |
| `remove` | Delete an installed pet |
| `doctor` | Check pet setup + terminal graphics support |

## `jettstui journey` (aliases: `learning`, `memory-graph`)

Timeline of learned skills + memories over time

| Subcommand | Description |
| --- | --- |
| `list` | List node ids (for delete/edit). |
| `delete` | Delete a learned skill (archived) or memory by node id. |
| `edit` | Edit a learned skill or memory by node id in $EDITOR. |

| Flag | Description |
| --- | --- |
| `--reveal` | Render the timeline built up to this point (0=oldest, 1=now). |
| `--play` | Animate the build-up over time (Ctrl-C to stop). |
| `--fps` | Animation frames per second for --play (default 12). |
| `--width` | Override render width in columns. |
| `--height` | Override render height in rows. |
| `--no-color` | Disable color output. |
| `--json` | Print the raw graph payload as JSON and exit. |

## `jettstui memory`

Configure external memory provider

| Subcommand | Description |
| --- | --- |
| `setup` | Interactive provider selection and configuration |
| `status` | Show current memory provider config |
| `off` | Disable external provider (built-in only) |
| `reset` | Erase all built-in memory (MEMORY.md and USER.md) |

## `jettstui tools`

Configure which tools are enabled per platform

| Subcommand | Description |
| --- | --- |
| `list` | Show all tools and their enabled/disabled status |
| `disable` | Disable toolsets or MCP tools |
| `enable` | Enable toolsets or MCP tools |
| `post-setup` | Run a provider's post-setup install hook (npm/pip/binary) |

| Flag | Description |
| --- | --- |
| `--summary` | Print a summary of enabled tools per platform and exit |

## `jettstui computer-use`

Manage the Computer Use (cua-driver) backend (macOS/Windows/Linux)

| Subcommand | Description |
| --- | --- |
| `install` | Install or repair the cua-driver binary (macOS/Windows/Linux) |
| `status` | Print whether cua-driver is installed and on PATH |
| `doctor` | Run cua-driver `health_report` and surface the check matrix |
| `permissions` | Check or grant macOS Accessibility + Screen Recording (macOS) |

## `jettstui mcp`

Manage MCP servers and run JettsTUI as an MCP server

| Subcommand | Description |
| --- | --- |
| `serve` | Run JettsTUI as an MCP server (expose conversations to other agents) |
| `add` | Add an MCP server (discovery-first install) |
| `remove` | Remove an MCP server |
| `list` | List configured MCP servers |
| `test` | Test MCP server connection |
| `configure` | Toggle tool selection |
| `login` | Force re-authentication for an OAuth-based MCP server |
| `reauth` | Re-authenticate one OAuth MCP server, or all of them (--all) |
| `picker` | Interactive catalog picker (also the default for `jettstui mcp`) |
| `catalog` | List curated MCPs available for one-click install |
| `install` | Install a catalog MCP by name (e.g. `jettstui mcp install n8n`) |

| Flag | Description |
| --- | --- |
| `--accept-hooks` | Auto-approve unseen shell hooks without a TTY prompt (equivalent to JETTSTUI_ACCEPT_HOOKS=1 / hooks_auto_accept: true). |

## `jettstui sessions`

Manage session history (list, rename, export, prune, delete)

| Subcommand | Description |
| --- | --- |
| `list` | List recent sessions |
| `export` | Export sessions to JSONL, Markdown, or QMD |
| `delete` | Delete a specific session |
| `prune` | Delete old sessions (filterable by time window, source, title, ...) |
| `archive` | Bulk-archive (soft-hide) sessions matching filters — no deletion |
| `optimize` | Reclaim disk space: merge FTS5 segments + VACUUM (no data change) |
| `optimize-storage` | Migrate the search index to the compact v23 layout (reclaims disk on large DBs) |
| `repair` | Repair a malformed state.db schema so hidden sessions reappear |
| `recover` | Rebuild canonical session data into a separate clean database |
| `stats` | Show session store statistics |
| `rename` | Set or change a session's title |
| `retitle-skills` | Re-title sessions whose auto-title came from a /skill's own text |
| `browse` | Interactive session picker — browse, search, and resume sessions |

## `jettstui insights`

Show usage insights and analytics

| Flag | Description |
| --- | --- |
| `--days` | Number of days to analyze (default: 30) |
| `--source` | Filter by platform (cli, telegram, discord, etc.) |

## `jettstui claw`

OpenClaw migration tools

| Subcommand | Description |
| --- | --- |
| `migrate` | Migrate from OpenClaw to JettsTUI |
| `cleanup` | Archive leftover OpenClaw directories after migration |

## `jettstui version`

Show version information

## `jettstui update`

Update JettsTUI Agent to the latest version

| Flag | Description |
| --- | --- |
| `--gateway` | Gateway mode: use file-based IPC for prompts instead of stdin (used internally by /update) |
| `--check` | Check whether an update is available without installing anything |
| `--no-backup` | Skip ALL pre-update backups for this run (both the quick state snapshot and the full zip; overrides updates.pre_update_backup) |
| `--backup` | Force a FULL pre-update backup (quick state snapshot + JETTSTUI_HOME zip) for this run, regardless of updates.pre_update_backup |
| `--yes, -y` | Assume yes for interactive prompts (config migration, stash restore). API-key entry is skipped; run 'jettstui config migrate' separately for those. |
| `--branch` | Update against this branch instead of the default (main). If the local checkout is on a different branch, jettstui will switch to the requested branch first (auto-stashing any uncommitted changes). |
| `--force` | Windows: proceed with the update even when another jettstui.exe is detected. The concurrent process will likely cause WinError 32 warnings and may leave a reboot-deferred .exe replacement. Does NOT bypass the venv-process guard (see --force-venv). |
| `--force-venv` | Windows: mutate the venv even while other processes are running from its interpreter (desktop backend, gateway, terminals). Those processes keep native .pyd files locked, so the dependency sync will likely fail partway and strand the install half-updated. Use only if you know the detected holders are false positives. |

## `jettstui uninstall`

Uninstall JettsTUI Agent

| Flag | Description |
| --- | --- |
| `--full` | Full uninstall - remove everything including configs and data |
| `--gui` | Uninstall only the desktop Chat GUI, leaving the agent intact |
| `--gui-summary` | Print a JSON summary of installed GUI/agent artifacts and exit (used by the desktop app to gate uninstall options) |
| `--yes, -y` | Skip confirmation prompts |
| `--dry-run` | Print what uninstall would remove without changing anything |

## `jettstui acp`

Run JettsTUI Agent as an ACP (Agent Client Protocol) server

| Flag | Description |
| --- | --- |
| `--accept-hooks` | Auto-approve unseen shell hooks without a TTY prompt (equivalent to JETTSTUI_ACCEPT_HOOKS=1 / hooks_auto_accept: true). |
| `--version` | Print JettsTUI ACP version and exit |
| `--check` | Verify ACP dependencies and adapter imports, then exit |
| `--setup` | Run interactive JettsTUI provider/model setup for ACP terminal auth |
| `--setup-browser` | Install agent-browser + Playwright Chromium into ~/.jettstui/node/ for browser tool support (idempotent). |
| `--yes, -y` | Accept all prompts (used by --setup-browser to skip the ~400 MB Chromium download confirmation). |

## `jettstui profile`

Manage profiles — multiple isolated JettsTUI instances

| Subcommand | Description |
| --- | --- |
| `list` | List all profiles |
| `use` | Set sticky default profile |
| `create` | Create a new profile |
| `delete` | Delete a profile |
| `describe` | Read or set a profile's description (used by the kanban orchestrator) |
| `show` | Show profile details |
| `alias` | Manage wrapper scripts |
| `rename` | Rename a profile |
| `export` | Export a profile to archive |
| `import` | Import a profile from archive |
| `install` | Install a profile distribution from a git URL or local directory |
| `update` | Re-pull a distribution and apply updates (user data preserved) |
| `info` | Show a profile's distribution manifest (version, requirements, source) |

## `jettstui completion`

Print shell completion script (bash, zsh, or fish)

## `jettstui dashboard`

Start the web UI dashboard

| Flag | Description |
| --- | --- |
| `--port` | Port (default 9119, 0 for auto-assign by OS) |
| `--host` | Host (default 127.0.0.1) |
| `--insecure` | DEPRECATED / NO-OP. Formerly bypassed auth on a non-loopback bind. As of the June 2026 hardening it no longer disables authentication — a public bind always requires an auth provider (password or OAuth). Bind 127.0.0.1 + tunnel to keep it local. |
| `--skip-build` | Skip the web UI build step and serve the existing dist directly. Useful for non-interactive contexts (Windows Scheduled Tasks, CI) where npm may not be available. Pre-build with: cd web && npm run build |
| `--isolated` | When launched from a named profile, run a dedicated server scoped to that profile instead of routing to the machine-level server. Default behavior is unified: profile launches attach to (or start) ONE machine-level server and preselect the profile. |
| `--stop` | Stop all running JettsTUI web server processes and exit |
| `--status` | List running JettsTUI web server processes and exit |
| `--no-open` | Don't open browser automatically |

## `jettstui serve`

Start the JettsTUI backend server (headless; powers the desktop app and remote backends)

| Flag | Description |
| --- | --- |
| `--port` | Port (default 9119, 0 for auto-assign by OS) |
| `--host` | Host (default 127.0.0.1) |
| `--insecure` | DEPRECATED / NO-OP. Formerly bypassed auth on a non-loopback bind. As of the June 2026 hardening it no longer disables authentication — a public bind always requires an auth provider (password or OAuth). Bind 127.0.0.1 + tunnel to keep it local. |
| `--skip-build` | Skip the web UI build step and serve the existing dist directly. Useful for non-interactive contexts (Windows Scheduled Tasks, CI) where npm may not be available. Pre-build with: cd web && npm run build |
| `--isolated` | When launched from a named profile, run a dedicated server scoped to that profile instead of routing to the machine-level server. Default behavior is unified: profile launches attach to (or start) ONE machine-level server and preselect the profile. |
| `--stop` | Stop all running JettsTUI web server processes and exit |
| `--status` | List running JettsTUI web server processes and exit |
| `--ssh-session-token-file` | Read a one-shot Desktop SSH session token from PATH |
| `--ssh-owner-nonce` | Identify a Desktop-owned SSH backend process |

## `jettstui desktop` (aliases: `gui`)

Build and launch the native desktop app

| Flag | Description |
| --- | --- |
| `--source` | Launch via `electron .` against apps/desktop/dist instead of the packaged app |
| `--build-only` | Build the desktop app but do not launch it (used by the installer's --update flow) |
| `--fake-boot` | Enable deterministic desktop boot delays for validating startup UI |
| `--ignore-existing` | Force Desktop to ignore any jettstui CLI already on PATH during backend resolution |
| `--jettstui-root` | Override the JettsTUI source root used by Desktop (sets JETTSTUI_DESKTOP_JETTSTUI_ROOT) |
| `--cwd` | Initial project directory for Desktop chat sessions (sets JETTSTUI_DESKTOP_CWD) |
| `--skip-build` | Skip npm install/package and launch the existing unpacked app from apps/desktop/release |
| `--force-build` | Force a full rebuild even if the content stamp matches |

## `jettstui logs`

View and filter JettsTUI log files

| Flag | Description |
| --- | --- |
| `-n, --lines` | Number of lines to show (default: 50) |
| `-f, --follow` | Follow the log in real time (like tail -f) |
| `--level` | Minimum log level to show (DEBUG, INFO, WARNING, ERROR) |
| `--session` | Filter lines containing this session ID substring |
| `--since` | Show lines since TIME ago (e.g. 1h, 30m, 2d) |
| `--component` | Filter by component: gateway, agent, tools, cli, cron, gui |

## `jettstui prompt-size`

Show a byte breakdown of the system prompt + tool schemas

| Flag | Description |
| --- | --- |
| `--platform` | Platform to simulate (cli, telegram, discord, ...). Default: cli |
| `--json` | Emit the breakdown as JSON |
