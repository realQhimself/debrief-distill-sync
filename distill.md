---
description: "Cross-session distillation: scan memory files, identify recurring patterns, propose rule updates"
---

# Distill — Cross-Session Pattern Analysis

Part of a 3-skill workflow: **debrief** (capture per session) → **distill** (analyze across sessions) → **sync** (coordinate across agents). Each works standalone.

Scan historical memory/diary files, identify recurring patterns, and propose writing mature patterns into your persistent rules (CLAUDE.md, MEMORY.md, or equivalent).

## Setup

1. Copy this file to your Claude Code commands directory (e.g., `~/.claude/commands/distill.md` for global, or `.claude/commands/distill.md` per-project).
2. This skill reads diary files produced by the debrief skill (or any dated markdown files in the same directory). Set your memory directory — the folder where you keep session notes, diary entries, or memory files. Update `MEMORY_DIR` in the bash blocks below to point there.
3. Ensure you have persistent rule files (CLAUDE.md, MEMORY.md, or similar) that this skill can reference and propose updates to.

## Parameters

- `/distill` — scan memory files from the last 7 days (default)
- `/distill 14d` — last 14 days
- `/distill 30d` — last 30 days
- `/distill all` — all memory files

Parse the argument. If it ends with `d`, extract the number as days. Calculate the cutoff date as today minus N days. Filter the file list to only include files with dates on or after the cutoff. If argument is `all`, skip date filtering. Default is 7 days.

## Steps

### 1. Read the processed log

Check for a dedup log to avoid re-analyzing files:

```bash
# Change this path to match your setup
MEMORY_DIR="$HOME/.claude/memory/diary"
mkdir -p "$MEMORY_DIR"

PROCESSED_LOG="$MEMORY_DIR/.distill-processed.log"
if [ -f "$PROCESSED_LOG" ]; then
  echo "=== Previously processed files ==="
  cat "$PROCESSED_LOG"
else
  echo "First run, no processing history"
fi
```

### 2. Determine scan scope

Based on the parameter, find memory files within the time window:

```bash
# Change this path to match your setup
MEMORY_DIR="$HOME/.claude/memory/diary"
mkdir -p "$MEMORY_DIR"

# List dated memory files (adjust the glob pattern to match your naming convention)
ls -1 "$MEMORY_DIR"/[0-9][0-9][0-9][0-9]-*.md 2>/dev/null | sort
```

Filter out files already recorded in `.distill-processed.log`. Apply date filtering based on the parsed parameter (cutoff date). If no new files need processing, inform the user and stop.

**Guardrail:** If more than 20 files match the scan range, read only the 20 most recent. Note in the report that older files were skipped.

### 3. Read all files for analysis

Read each unprocessed memory file. Also read these reference files:

- Your long-term memory file (MEMORY.md or equivalent)
- Your Claude Code rules file (CLAUDE.md or equivalent)

These are needed to detect rule violations and avoid proposing rules that already exist.

### 4. Analyze patterns

Extract patterns across 6 categories:

#### A. Work style preferences
Recurring work habits, communication preferences, decision-making style.
Example: prefers background execution, dislikes verbose summaries, specific review workflow.

#### B. Corrections
Repeated corrections of the same type of mistake by the AI.
Example: user repeatedly says "don't summarize at the end", "check before asking me".

#### C. Architecture / technical decisions
Recurring technology choices, architecture preferences, toolchain selections.
Example: framework preferences, API design style, deployment patterns.

#### D. Anti-patterns
Recurring pitfalls, mistakes, or inefficient approaches.
Example: proceeding without verifying prerequisites, reading only part of a document before acting.

#### E. Efficiency patterns
Approaches repeatedly proven effective.
Example: testing API keys before writing feature code, updating docs immediately after infra changes.

#### F. Project-specific patterns
Recurring patterns within a specific project.
Example: a particular publish step is always forgotten, a cron job fails at specific times.

### 5. Frequency thresholds

Count the number of diary FILES that mention the same theme (semantic similarity, not exact keyword match). Different phrasings of the same lesson count as one pattern.

| File Count | Level | Action |
|------------|-------|--------|
| 1 | Observation | Do not report. Stays in source files. |
| 2 | Pattern | Report, mark as `Pattern`, suggest monitoring. |
| 3+ | Strong Pattern | Report, mark as `Strong Pattern`, suggest writing to rules. |

### 6. Detect rule violations

**Highest priority.** Check whether any memory file records behavior that violates an existing rule in MEMORY.md or CLAUDE.md.

If found:
- Rule exists but was violated: suggest **strengthening** the rule (add specificity, examples, or guardrails)
- Rule itself is flawed and caused the violation: suggest **revising** the rule

### 7. Generate reflection report

Output format:

```markdown
# Distill Report — YYYY-MM-DD

## Scan Range
- Files: N new (M total in directory)
- Period: YYYY-MM-DD ~ YYYY-MM-DD

## Strong Patterns (suggest writing to rules)

### 1. [Pattern Name]
- **Category:** [A-F from above]
- **Occurrences:** N files
- **Sources:** [list of memory files]
- **Description:** [one sentence]
- **Suggested target:** MEMORY.md / CLAUDE.md
- **Suggested rule text:** [ready-to-paste one-liner]

## Patterns (keep watching)

### 1. [Pattern Name]
- **Category:** [A-F]
- **Occurrences:** 2 files
- **Sources:** [file list]
- **Description:** [one sentence]

## Rule Violations

### 1. [Violated Rule]
- **Rule source:** MEMORY.md line N / CLAUDE.md line N
- **Violation found in:** [memory file]
- **Suggestion:** strengthen / revise

## Single Observations
- N single observations remain in original files (not reported)
```

### 8. Ask for approval

**Never modify MEMORY.md or CLAUDE.md automatically.**

Present the report and ask for each item:
- "Write this rule? Where?"
- Only execute changes after explicit approval.

### 9. Execute approved changes

For approved items:
- Strong patterns: write to the approved target file in the appropriate section
- Rule violations: strengthen or revise the rule as approved
- Format: concise imperative sentence, matching existing rule style

### 10. Update the processed log

Record the files analyzed in this run. One filename per line, no comments:

```bash
# Change this path to match your setup
MEMORY_DIR="$HOME/.claude/memory/diary"
mkdir -p "$MEMORY_DIR"

PROCESSED_LOG="$MEMORY_DIR/.distill-processed.log"
# Append each processed filename (without path), one per line
echo "example-file.md" >> "$PROCESSED_LOG"
```

### 11. Summary

Report to the user:
- Number of files scanned
- Count of strong patterns, patterns, and rule violations found
- Number of rules written (after approval)
- Suggested next run timing based on memory accumulation rate
