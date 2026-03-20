---
description: "Session debrief: extract decisions, corrections, and patterns — skip everything else"
---

# Debrief — Session Learning Capture

Extract only what changes future behavior from the current session. Skip everything else.

## Philosophy

Most session logs become noise nobody reads. This skill takes the opposite approach: **aggressive filtering**. It captures decisions, corrections, patterns, and lessons — and explicitly throws away execution details, debug traces, and anything already in code or git. One week later, every line in your diary should still be useful.

Part of a 3-skill workflow: **debrief** (capture per session) → **distill** (analyze across sessions) → **sync** (coordinate across agents). Each works standalone.

## Setup

1. Copy this file to `~/.claude/commands/debrief.md`
2. Diary files are named `YYYY-MM-DD.md` — one file per day, multiple sessions append to the same file

---

## Principles

- **Only long-term value**: decisions, corrections, preferences, lessons, patterns. No play-by-play.
- **Append to today's file**: write to `$DIARY_DIR/YYYY-MM-DD.md`, append new sections, never overwrite.
- **Timestamped sections**: use `## [HH:MM] Title` format for each entry.

## Steps

### 1. Review the current session

Extract from conversation context (no need to read JSONL files):

- What did the user ask for? What was the outcome?
- What key decisions were made? Why?
- What did the user correct? ("not like that", "use X not Y", "stop doing that")
- Any new preferences or work habits discovered?
- What went wrong? How was it fixed?
- Any reusable patterns worth noting?

### 2. Filter noise

**The test**: if this information won't help a future session, don't write it.

**Don't write**:
- Execution details ("edited file X line Y")
- Anything visible in code or git history
- One-off debugging steps
- Rules already in CLAUDE.md or MEMORY.md

**Do write**:
- New preferences or workflow adjustments
- Lessons learned (especially from mistakes)
- Important architecture or direction decisions with reasoning
- User corrections (these are the highest-value entries)
- Cross-project patterns
- Project status changes (started, paused, completed, pivoted)

### 3. Check if today's file exists

```bash
# Change this path to your preferred diary location
DIARY_DIR="$HOME/.claude/memory/diary"

mkdir -p "$DIARY_DIR" && \
TODAY=$(date +%Y-%m-%d) && \
DIARY_FILE="$DIARY_DIR/${TODAY}.md" && \
if [ -f "$DIARY_FILE" ]; then
  echo "EXISTS: $DIARY_FILE"
  echo "Will APPEND to existing file"
else
  echo "NEW: $DIARY_FILE"
  echo "Will CREATE new file"
fi
```

### 4. Write the diary entry

**If file exists**: Read the current file content with the Read tool, then use the Write tool to rewrite the full file with the new entry appended at the end.

**If file is new**: use the Write tool to create it, first line `# YYYY-MM-DD`.

Entry format:

```markdown
## [HH:MM] Session title

### What was done
- [2-3 sentences summarizing the core work]

### Key decisions
- [Decision] — Reason: [why]

### Corrections
- User said: [quote or paraphrase] → Lesson: [extracted rule]

### New preferences / habits
- [Description]

### Pitfalls & fixes
- Problem: [what] → Fix: [how] → Lesson: [how to avoid next time]

### Patterns worth reusing
- [Pattern description]
```

**Important**: Only write sections that have content. If a section has nothing, skip it entirely — no empty sections.

### 5. Check for pattern escalation

Read the last 3-5 diary files in the same directory. Look for similar decisions, corrections, or patterns. Count files that mention the same theme (not exact word matches — semantic similarity counts).

- Appeared 2 times: tag as `[pattern]`, keep in diary for observation
- Appeared 3+ times: suggest upgrading to MEMORY.md or CLAUDE.md

If escalation is warranted, **don't modify rules files directly** — ask the user:
> "This pattern has appeared N times: [description]. Suggest writing to MEMORY.md / CLAUDE.md. Should I add it?"

### 6. Confirm

Tell the user:
- Which file was written to
- How many entries were recorded (one-line summary)
- Whether any patterns are candidates for escalation
