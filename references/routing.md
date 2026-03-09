# Runner Routing Guide

## When to Use Codex

- Repository changes: implementation, bug fixes, feature additions
- Structured code modifications with clear scope
- When `--full-auto` sandboxing is desired (network-disabled, filesystem-limited)
- Project already has `.codex/` configuration
- **Requires a git repository** as the working directory

## When to Use Claude Code

- Large-context reasoning across many files
- Architecture analysis and design
- Refactor planning and review
- Tasks requiring web search or external tool access
- No git repository requirement
- `--print` mode produces non-interactive output

## Default

Use **Codex** when either runner would work. Its sandbox isolation provides a safer default for automated code changes.

## Quick Reference

| Factor                  | Codex            | Claude Code        |
|-------------------------|------------------|--------------------|
| Sandbox isolation       | Yes (default)    | No                 |
| Git repo required       | Yes              | No                 |
| Best for                | Code changes     | Analysis/reasoning |
| Output mode             | `exec`           | `--print`          |
| Network access          | Disabled         | Available          |
