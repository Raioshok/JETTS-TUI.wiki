# Configuration

- `config.yaml` — every behavioral setting.
- `.env` — secrets only (API keys, tokens, passwords).

```bash
jettstui config show
jettstui config edit
jettstui config get display.skin
jettstui config set display.skin mono
jettstui config unset display.skin
jettstui config path | env-path
jettstui config check             # validate
jettstui config migrate           # upgrade an old config
```

The dashboard's **Config** and **Keys** pages edit the same files.

## Main sections

`model`, `agent`, `terminal`, `compression`, `display`, `stt`, `tts`, `memory`, `security`, `delegation`, `smart_model_routing`, `checkpoints`, `auxiliary`, `curator`, `skills`, `gateway`, `logging`, `cron`, `profiles`, `plugins`, `kanban`, `mcp_servers`, `quick_commands`.

## Example

```yaml
model:
  provider: openrouter
  default: anthropic/claude-sonnet-4.6
terminal:
  backend: local
  cwd: ~/projects
display:
  skin: studio
delegation:
  max_concurrent_children: 3
compression:
  enabled: true
```

The working directory is the current directory for the CLI and TUI, and `terminal.cwd` for the messaging gateway.
