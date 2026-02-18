# CLAUDE.md

claude-reflect: two-stage self-learning plugin for Claude Code. Hooks capture corrections automatically; `/reflect` processes them with human review before writing to CLAUDE.md.

## Commands

```bash
# Test capture hook with simulated input
echo '{"prompt":"no, use gpt-5.1 not gpt-5"}' | python3 scripts/capture_learning.py

# View current learnings queue
cat ~/.claude/learnings-queue.json

# Test session extraction (corrections only)
python3 scripts/extract_session_learnings.py ~/.claude/projects/[PROJECT]/*.jsonl --corrections-only

# Compare regex vs semantic detection on a project
python scripts/compare_detection.py --project .

# Run tests
python -m pytest tests/ -v

# Clear queue for testing
echo "[]" > ~/.claude/learnings-queue.json
```

## Architecture

```
.claude-plugin/plugin.json  → Plugin manifest
hooks/hooks.json            → Hook event registrations
scripts/                    → Hook scripts + extraction utilities
scripts/lib/                → reflect_utils.py, semantic_detector.py
commands/                   → Skill markdown files (/reflect, /reflect-skills, etc.)
SKILL.md                    → Context injected when plugin is active
tests/                      → pytest suite (160 tests)
```

### Data Flow

1. User prompt → `capture_learning.py` (UserPromptSubmit) → `~/.claude/learnings-queue.json`
2. `/reflect` → reads queue + optional session scan → semantic validation → human review → writes CLAUDE.md / AGENTS.md
3. `/reflect-skills` → scans sessions → AI-powered pattern analysis → generates `commands/*.md` skill files

### Session File Format

JSONL at `~/.claude/projects/[PROJECT_FOLDER]/`:

- User messages: `{"type":"user","message":{"content":[{"type":"text","text":"..."}]},"isMeta":false}`
- Tool rejections: `{"type":"user","message":{"content":[{"type":"tool_result","is_error":true,"content":"...the user said:\n[feedback]"}]}}`
- Filter `isMeta:true` to exclude command expansions

### Queue Item Schema

```json
{
  "type": "auto|explicit|positive|guardrail",
  "message": "user's original text",
  "timestamp": "ISO8601",
  "project": "/path/to/project",
  "patterns": "matched pattern names",
  "confidence": 0.75,
  "sentiment": "correction|positive",
  "decay_days": 90
}
```

## Key Files

| File                                | Purpose                                                  |
| ----------------------------------- | -------------------------------------------------------- |
| `scripts/lib/reflect_utils.py`      | Shared paths, queue ops, regex pattern detection         |
| `scripts/lib/semantic_detector.py`  | AI validation via `claude -p`; falls back to regex       |
| `scripts/capture_learning.py`       | UserPromptSubmit hook — pattern match + confidence score |
| `scripts/check_learnings.py`        | PreCompact hook — backup queue before context compaction |
| `scripts/session_start_reminder.py` | SessionStart hook — remind if queue non-empty            |
| `scripts/post_commit_reminder.py`   | PostToolUse hook — nudge to /reflect after commits       |
| `commands/reflect.md`               | 850+ line /reflect workflow definition                   |
| `commands/reflect-skills.md`        | /reflect-skills skill discovery workflow                 |
| `hooks/hooks.json`                  | Hook event → script bindings                             |

## Detection Patterns

| Pattern                     | Example                       | Confidence |
| --------------------------- | ----------------------------- | ---------- |
| `no, use X` / `use X not Y` | "no, use gpt-5.1 not gpt-5"   | 0.70–0.85  |
| `don't use`                 | "don't use var, use let"      | 0.70–0.85  |
| `remember:` prefix          | "remember: always test first" | 0.90       |
| `actually...`               | "actually, I meant..."        | 0.65–0.75  |
| Guardrail patterns          | "don't refactor unless asked" | 0.85–0.90  |
| Positive feedback           | "perfect!", "nailed it"       | 0.70       |

## Output Targets

`/reflect` can route learnings to:

- `~/.claude/CLAUDE.md` — global rules
- `./CLAUDE.md` — project-specific rules
- `./AGENTS.md` — industry-standard format
- `.claude/commands/*.md` — skill file routing (when correction follows a skill invocation)

## Anti-Patterns

- Do not run `/reflect` expecting it to auto-approve — human review is required by design
- Do not edit `~/.claude/learnings-queue.json` manually while a session is running (race condition with hooks)
- Do not skip semantic validation step — regex alone produces false positives
- Do not commit session JSONL files — they contain full conversation history

## Releasing

See [RELEASING.md](RELEASING.md) for version bump checklist and release process.
