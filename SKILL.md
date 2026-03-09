---
name: coding-supervisor
description: >-
  Manage external coding agents (Codex CLI, Claude Code CLI) in tracked tmux
  sessions with lifecycle state, completion notifications, and task history.
  Use when you want structured task tracking for multi-step projects,
  automatic completion notifications, inspectable tmux sessions the user
  can attach to, or orchestrating multiple concurrent coding tasks.
  NOT for: simple one-shot commands (use exec tool), OpenClaw-to-OpenClaw
  delegation (use sessions_spawn), or interactive tmux control of existing
  sessions (use tmux skill).
metadata:
  openclaw:
    emoji: "\U0001F39B"
    requires:
      anyBins: ["codex", "claude"]
      bins: ["tmux"]
---

# Supervisor Skill

Launch and manage coding agents (Codex CLI, Claude Code CLI) in tracked tmux sessions with lifecycle state, automatic completion notifications, and task history.

## Quick Start

### Launch a Codex worker

```bash
scripts/run-worker --runner codex --workdir /path/to/repo --prompt "Add input validation to the API"
# Prints: 20260309-a1b2c3
```

### Launch a Claude Code worker

```bash
scripts/run-worker --runner claude --workdir /path/to/project --prompt "Analyze the auth architecture"
```

### Check task status

```bash
scripts/task status 20260309-a1b2c3
# 20260309-a1b2c3  codex  done  exit:0  2m15s  'Add input validation to the API'
```

### List all tasks

```bash
scripts/task list
scripts/task list --state running
```

## Script Reference

### `scripts/run-worker`

Launch a coding agent in a tracked tmux session.

```
run-worker --runner <codex|claude> --workdir <path> --prompt "<text>"
           [--task-id <id>] [--model <model>] [--notify-channel <target>]
```

| Flag               | Required | Description                              |
|---------------------|----------|------------------------------------------|
| `--runner`          | Yes      | `codex` or `claude`                      |
| `--workdir`         | Yes      | Working directory for the agent          |
| `--prompt`          | Yes      | Task prompt                              |
| `--task-id`         | No       | Custom task ID (auto-generated if omitted)|
| `--model`           | No       | Model override                           |
| `--notify-channel`  | No       | Channel for completion notification      |

### `scripts/task`

Query and manage tasks.

| Subcommand | Usage                                | Description                          |
|------------|--------------------------------------|--------------------------------------|
| `status`   | `task status <task-id>`              | One-line summary with liveness check |
| `list`     | `task list [--state <filter>]`       | Table of all tasks                   |
| `cancel`   | `task cancel <task-id>`              | Send C-c, kill session, mark cancelled|
| `log`      | `task log <task-id> [--lines N]`     | Capture tmux pane output (default 50)|
| `inspect`  | `task inspect <task-id>`             | Pretty-print full state.json         |
| `clean`    | `task clean [--before YYYYMMDD]`     | Remove old completed/failed tasks    |

### `scripts/notify`

Update task state and fire notifications. Called automatically by run-worker on completion; rarely needed directly.

```
notify --task-id <id> --status <done|failed> [--exit-code N] [--channel <target>]
```

## Manual Takeover

Every task runs in a tmux session named `oc-<runner>-<taskid>`. To attach:

```bash
tmux attach -t oc-codex-20260309-a1b2c3
```

You can inspect, interact with, or take over the running agent. Detach with `Ctrl-b d`.

## Runner Selection

- **Codex**: Best for code changes in git repos. Runs in a sandbox (no network).
- **Claude Code**: Best for analysis, reasoning, and non-git workspaces.
- Default to Codex when either would work.

See `references/routing.md` for detailed guidance.

## State and Lifecycle

Tasks have persistent state in `runtime/tasks/<task-id>/state.json`. States: `running` → `done` | `failed` | `cancelled`.

On completion, the skill automatically:
1. Captures the last 50 lines of tmux output to `output.log`
2. Updates `state.json` with exit code and timestamps
3. Fires an `openclaw system event` notification
4. Optionally messages a notification channel

The `task status` and `task list` commands also detect crashed sessions (tmux gone but state says running) and auto-correct them.

See `references/architecture.md` for the full state schema and design details.
