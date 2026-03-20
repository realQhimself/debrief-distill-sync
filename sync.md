---
description: "Task alignment: sync this session's work to a shared task control file for all agents to read"
---

# Sync — Multi-Agent Task Alignment

Part of a 3-skill workflow: **debrief** (capture per session) → **distill** (analyze across sessions) → **sync** (coordinate across agents). Each works standalone. Sync is designed for multi-agent setups.

Write what was done in this session to a shared task control file, so other agents (Claude Code, Codex, custom agents, etc.) can see it next time they start.

## Why this exists

When you work with multiple AI agents, work done in one agent is invisible to the others. There's no shared memory by default. This skill lets you manually trigger a sync at the end of each session to keep a single source of truth for task status.

## Setup

1. **Install**: Copy this file to `~/.claude/commands/sync.md`
2. **Create a task control file**: A markdown file with a task table. Default location: `$HOME/.claude/tasks.md`. You can put it elsewhere (a repo, a shared folder), but pick one path and stick with it. Example format:

```markdown
## Active Tasks

| Task | Status | Updated | Next step |
|------|--------|---------|-----------|
| Build auth flow | active | 2026-03-18 | Add token refresh |
| Fix search bug | done | 2026-03-17 | — |

## Recent completions
- 2026-03-17: Fixed search bug (#42)

## Archive
```

3. **Configure the path**: Replace `TASK_CONTROL_FILE` below with the absolute path to your file. If you used the default, set it to `$HOME/.claude/tasks.md`.

---

## Task control file

`TASK_CONTROL_FILE`

## Steps

### 1. Review this session

Extract from conversation context:

- Which tasks were worked on? (new, progressed, or completed)
- Which task statuses changed? (planned -> active, active -> done, active -> blocked, etc.)
- Any new tasks discovered that should be tracked?

If this session had no task-related work (pure Q&A, brainstorming, etc.), tell the user "No task changes this session — nothing to sync" and stop.

### 2. Read current task control file

```bash
if [ ! -f TASK_CONTROL_FILE ]; then
  echo "ERROR: Task control file not found at TASK_CONTROL_FILE"
  echo "Create one first using the example format in the Setup section of this skill, then re-run /sync."
  exit 1
fi
cat TASK_CONTROL_FILE
```

Read through it and locate the sections that need updating.

Important: if significant time passed since you last read the file (e.g., a long conversation happened between steps), re-read it immediately before writing to avoid overwriting changes made by other agents.

### 3. Update the task control file

Update based on what actually changed. This may include:

- **Status changes**: Update the status column for affected tasks (e.g., active -> done)
- **Update dates**: Set the "Updated" column to today's date
- **Next steps**: If a task is still in progress, update the "Next step" column
- **New task rows**: If this session started a task not yet in the file, add a row under the appropriate section
- **Completion log**: Add a line to the recent completions section

**Update principles**:

- Only modify what changed — don't touch unrelated content
- Preserve existing table format and structure
- Use absolute dates (YYYY-MM-DD), never "today"
- Status values: planned / active / done / blocked / paused. For blocked tasks, add what it's blocked on in the "Next step" column (e.g., "blocked — waiting on API key from team lead")
- This skill assumes one user triggers /sync at a time (you can only be in one session at once). If multiple users share the file, coordinate sync timing to avoid overwrites
- When the active task table exceeds ~20 rows, move completed tasks older than 2 weeks to an "## Archive" section at the bottom of the file

### 4. Confirm

Tell the user:

- Which tasks were updated (one line summary)
- If nothing changed, explain why
