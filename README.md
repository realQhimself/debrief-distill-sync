# Claude Code Skills: Debrief → Distill → Sync

Three slash commands for Claude Code that form a learning and coordination loop.

```
/debrief  →  /distill  →  /sync
capture      analyze      coordinate
```

**Debrief** captures what matters from each session — decisions, corrections, patterns — and throws away everything else. Most session logs become noise; this one stays useful a week later.

**Distill** scans your debrief history, finds recurring patterns, and proposes writing mature ones into your rules (CLAUDE.md / MEMORY.md). Six analysis categories, frequency thresholds, and rule-violation detection.

**Sync** solves multi-agent task alignment. If you work with multiple AI agents, work done in one is invisible to the others. Sync writes task status to a shared file so every agent starts with the same picture.

## Install

Copy the skills you want to `~/.claude/commands/`:

```bash
# All three
cp debrief.md distill.md sync.md ~/.claude/commands/

# Or just the ones you need — each works standalone
cp debrief.md ~/.claude/commands/
```

Then use them in Claude Code:

```
/debrief          # end of session — capture learnings
/distill          # every few days — find patterns
/distill 14d      # scan last 14 days
/sync             # end of session — update shared task status
```

## Who needs what

| You are... | Install |
|---|---|
| Solo developer, one agent | debrief + distill |
| Working with multiple AI agents | debrief + distill + sync |
| Just want pattern analysis | distill (bring your own diary files) |

## Configuration

Each skill has a setup section at the top explaining what to configure. The main thing: set your file paths.

| Skill | Path to set | Default |
|---|---|---|
| debrief | `DIARY_DIR` in bash block | `$HOME/.claude/memory/diary` |
| distill | `MEMORY_DIR` in bash block | `$HOME/.claude/memory/diary` (same as debrief) |
| sync | `TASK_CONTROL_FILE` | `$HOME/.claude/tasks.md` |

## Compatibility

These skills are built for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Sync works between any agents that can read and write a shared markdown file — including OpenClaw, custom agent frameworks, or multiple Claude Code instances. The concepts (aggressive filtering, pattern escalation, shared task files) can be adapted to other AI coding tools.

## License

MIT
