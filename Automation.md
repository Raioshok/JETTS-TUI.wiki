# Automation

## Subagents

The agent calls `delegate_task` to hand work to isolated subagents — one at a time, in parallel batches, or in the background. Tune under `delegation:` in `config.yaml` (`max_concurrent_children`, `max_spawn_depth`, `orchestrator_enabled`, ...).

## Kanban

A durable multi-agent board. Profiles act as workers; the dispatcher claims ready tasks and spawns them.

```bash
jettstui kanban init
jettstui kanban create "Implement login endpoint" --assignee backend-dev
jettstui kanban list
jettstui kanban show <task-id>
jettstui kanban swarm ...         # fan a goal out into tasks
jettstui kanban dispatch          # one dispatcher pass
jettstui kanban daemon            # standalone dispatcher
```

The board is also a page in the web dashboard.

## Cron

```bash
jettstui cron create "every monday 9am" "Summarize last week's merged PRs" --deliver telegram
jettstui cron list | edit | pause | resume | run | remove | runs
```

Schedules accept durations (`30m`), phrases (`every 2h`), cron expressions (`0 9 * * *`), and ISO timestamps. Jobs can run a pre-script, chain from another job, use their own model, and deliver to any platform. Inside a conversation use `/cron`.

## Webhooks

```bash
jettstui webhook subscribe github-prs --prompt "Review this PR" --deliver slack
jettstui webhook list | test | remove
```

## More

- **Goals** — `/goal` keeps a long-running objective with progress tracking.
- **Background processes** — the terminal tool can run commands in the background and notify on completion.
- **Shell hooks** — `jettstui hooks list|test|revoke|doctor`.
- **Projects** — `jettstui project create|use|add-folder|bind-board`.
- **Worktrees** — `jettstui -w` runs in an isolated git worktree.
- **Checkpoints** — `jettstui checkpoints` and `/rollback`.
