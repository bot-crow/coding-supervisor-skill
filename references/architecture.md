# Supervisor Skill Architecture

## Directory Layout

```
openclaw-supervisor-skill/
├── SKILL.md                     # Skill definition loaded by OpenClaw
├── scripts/
│   ├── run-worker               # Launch worker in tmux, init state
│   ├── task                     # Subcommand tool for task management
│   └── notify                   # Update state + fire notifications
├── references/
│   ├── routing.md               # Runner selection guide
│   └── architecture.md          # This file
└── runtime/
    └── tasks/                   # One subdir per task (gitignored)
        └── <task-id>/
            ├── state.json       # Task state
            └── output.log       # Captured on completion
```

## State Machine

```
running ──→ done       (exit code 0)
       ──→ failed      (exit code != 0, or tmux session disappears)
       ──→ cancelled   (manual cancel via `task cancel`)
```

Terminal states: `done`, `failed`, `cancelled`. No transitions out of terminal states.

## state.json Schema

| Field           | Type          | Description                              |
|-----------------|---------------|------------------------------------------|
| `taskId`        | string        | Unique ID, format: `YYYYMMDD-<hex>`      |
| `runner`        | string        | `codex` or `claude`                      |
| `state`         | string        | `running`, `done`, `failed`, `cancelled` |
| `workdir`       | string        | Absolute path to working directory       |
| `prompt`        | string        | Task prompt text                         |
| `model`         | string\|null  | Model override if specified              |
| `tmuxSession`   | string        | tmux session name                        |
| `notifyChannel` | string\|null  | Notification target                      |
| `createdAt`     | ISO 8601      | Task creation time                       |
| `updatedAt`     | ISO 8601      | Last state update time                   |
| `exitCode`      | int\|null     | Process exit code                        |
| `error`         | string\|null  | Error description if failed              |
| `completedAt`   | ISO 8601\|null| When task reached terminal state         |
| `notifiedAt`    | ISO 8601\|null| When notification was sent               |
| `pid`           | int\|null     | tmux pane PID                            |

## tmux Session Naming

Format: `oc-<runner>-<taskid>`

Examples:
- `oc-codex-20260309-a1b2c3`
- `oc-claude-20260309-f4e5d6`

The `oc-` prefix avoids collision with the tmux skill's `shared` and `worker-N` sessions.

## Push + Poll Model

- **Push**: On task completion, `notify` fires an `openclaw system event` and optionally sends to a channel. OpenClaw receives this as a system notification.
- **Poll**: The `task status` and `task list` commands check tmux liveness and auto-correct stale `running` states. This handles cases where notification failed or the session crashed before `notify` ran.

Both mechanisms together ensure the supervisor never loses track of a task.

## Relationship to Other Skills

### coding-agent skill
The `coding-agent` skill launches workers via OpenClaw's built-in `bash` tool in background mode and polls with `process action:log`. The supervisor skill adds:
- Persistent file-based state that survives OpenClaw restarts
- Automatic completion notifications (no polling needed)
- Task history and cleanup
- tmux sessions the user can attach to and inspect

### sessions_spawn
`sessions_spawn` delegates work to other OpenClaw instances (OpenClaw-to-OpenClaw). The supervisor skill manages external CLI tools (Codex, Claude Code) that are not OpenClaw instances.

### tmux skill
The tmux skill provides general-purpose tmux session management. The supervisor skill uses tmux as an implementation detail with its own naming convention (`oc-*`), and adds lifecycle tracking on top.
