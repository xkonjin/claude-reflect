# claude-reflect

Self-learning plugin for Claude Code. Captures corrections in real-time via hooks, queues them, and lets you review before writing to CLAUDE.md.

```mermaid
flowchart LR
    subgraph Capture["Auto Capture"]
        A[User prompt] --> B[UserPromptSubmit hook]
        B --> C{Regex + confidence}
        C -->|match| D[learnings-queue.json]
    end
    subgraph Process["/reflect"]
        D --> E[Semantic AI validation]
        E --> F[Human review]
        F -->|approve| G[CLAUDE.md / AGENTS.md]
        F -->|skill route| H[commands/*.md]
    end
```

## Quick Start

```bash
# Install via plugin marketplace
claude plugin marketplace add bayramannakov/claude-reflect
claude plugin install claude-reflect@claude-reflect-marketplace
# Restart Claude Code

# View queued learnings
/view-queue

# Process queue with human review
/reflect

# Discover skill candidates from session history
/reflect-skills
```

## Stack

| Component        | Tech                             |
| ---------------- | -------------------------------- |
| Language         | Python 3.6+                      |
| Hook system      | Claude Code Plugin JSON          |
| Pattern matching | Python `re` module               |
| AI validation    | `claude -p --output-format json` |
| Storage          | JSON files (`~/.claude/`)        |
| Tests            | pytest (160 tests)               |

## Commands

| Command                   | Description                                    |
| ------------------------- | ---------------------------------------------- |
| `/reflect`                | Process queue with human review                |
| `/reflect --scan-history` | Scan all past sessions for missed learnings    |
| `/reflect --dry-run`      | Preview without writing                        |
| `/reflect --dedupe`       | Consolidate similar CLAUDE.md entries          |
| `/reflect-skills`         | Discover repeating patterns → skill candidates |
| `/view-queue`             | Show pending queue                             |
| `/skip-reflect`           | Discard entire queue                           |

## Hook Events

| Hook               | Script                      | Trigger                         |
| ------------------ | --------------------------- | ------------------------------- |
| SessionStart       | `session_start_reminder.py` | Remind if queue non-empty       |
| UserPromptSubmit   | `capture_learning.py`       | Detect + queue corrections      |
| PreCompact         | `check_learnings.py`        | Backup queue before compaction  |
| PostToolUse (Bash) | `post_commit_reminder.py`   | Remind to /reflect after commit |
