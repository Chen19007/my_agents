# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Claude Code Subagents** project for developing and managing custom Claude Code subagents. Each subagent is a Markdown file with YAML frontmatter defining its configuration.

## Directory Structure

```
D:/project/docs/my_agents/
├── scratchpad.md         # Subagent: Isolated experimental environment
├── another-agent.md      # Another subagent
└── CLAUDE.md             # This file
```

## Subagent File Format

Each subagent is a `.md` file with:

```yaml
---
name: agent-name
description: When Claude should delegate to this subagent
model: sonnet|opus|haiku|inherit
tools: [Read, Bash, ...]  # Optional: inherits all if omitted
---

# System Prompt

Detailed instructions for when this subagent is invoked.
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier (lowercase letters + hyphens) |
| `description` | Yes | When Claude should delegate; include "Use proactively" to encourage automatic delegation |
| `model` | No | Model to use (default: `sonnet`) |
| `tools` | No | Tools allowed (inherits all if omitted) |
| `disallowedTools` | No | Tools to deny |
| `permissionMode` | No | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |

## Deployment

Subagents are loaded at session start from these locations (priority order):

| Location | Scope | Priority |
|----------|-------|----------|
| `--agents` CLI flag | Current session | 1 (highest) |
| `.claude/agents/` | Current project | 2 |
| `~/.claude/agents/` | All projects | 3 |
| Plugin `agents/` | Where enabled | 4 (lowest) |

### Deploy Commands

```bash
# User-level (recommended, all projects)
cp /d/project/docs/my_agents/<agent-name>.md ~/.claude/agents/<agent-name>.md

# Project-level (current project only)
mkdir -p .claude/agents
cp <agent-name>.md .claude/agents/<agent-name>.md
```

## Subagent vs Skill

| Aspect | Subagent | Skill |
|--------|----------|-------|
| Context | Isolated, independent | Runs in main conversation |
| Tool calls | Hidden from main context | Visible in main history |
| Use when | Self-contained tasks, verbose output | Reusable workflows, main context needed |
| Trigger | Auto-matched by description or explicit request | `/skill-name` command |

## Automatic Delegation

Claude matches subagents based on:
1. User request keywords (e.g., "试一下", "测试", "验证")
2. `description` field content
3. Current context and task characteristics

Include "Use proactively" in `description` to encourage automatic delegation.

## Verification

After deployment, verify subagent is loaded:

```bash
# In Claude Code
/agents
```

Should list your custom subagents alongside built-ins (Explore, Plan, general-purpose).
