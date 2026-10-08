# Quick start

## 1. Pick a model

```bash
jettstui model
```

Choose a provider, sign in or paste an API key, and pick a model. The list is fetched live from the provider. You can switch at any time with `/model` inside a conversation.

## 2. Talk to it

```bash
jettstui
```

Type a request and press Enter. Useful keys and commands in the TUI:

| Action | How |
| --- | --- |
| Interrupt the agent | `Ctrl+C`, or just send a new message |
| Reference a file | `@path/to/file` |
| Browse commands | `/` then `Tab` |
| Start over | `/new` |
| Resume an earlier session | `/resume` or `jettstui -c` |
| Undo / retry the last turn | `/undo`, `/retry` |
| Leave | `/quit` |

## 3. Useful next steps

```bash
jettstui                  # full-screen terminal UI
jettstui model            # choose a provider and model
jettstui tools            # enable or disable toolsets
jettstui setup            # complete setup wizard
jettstui -z "summarize README.md"   # one-shot prompt, prints the answer
jettstui gateway setup    # connect Telegram, Discord, Slack, ...
jettstui gateway start    # run the messaging gateway
jettstui dashboard        # web dashboard on http://127.0.0.1:9119
jettstui desktop          # launch the desktop app
jettstui doctor           # diagnose configuration problems
jettstui update           # update to the latest version
```

- Turn toolsets on or off: `jettstui tools`.
- Give it a personality: put a `SOUL.md` in `~/.jettstui/` or use `/personality`.
- Add project instructions: put an `AGENTS.md` in your repository root.
- Connect a chat app: `jettstui gateway setup`, then see [Messaging gateway](Messaging-Gateway).
- Coming from OpenClaw? `jettstui claw migrate` imports your persona, memories, skills, and settings (`--dry-run` to preview).
