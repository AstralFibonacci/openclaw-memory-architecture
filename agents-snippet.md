# AGENTS.md Snippet

Copy and paste the block below into your workspace's `AGENTS.md` file.

---

```markdown
## Memory Architecture

This workspace uses a two-layer memory system.

### Layer 1 — Semantic Memory (workspace root)
- `memory.md` — durable facts, preferences, decisions that are always true
  - Load at the start of every session
  - Update when something permanently changes
  - No dates, no one-time events

### Layer 2 — Episodic Memory (workspace root)
- `memory/YYYY-MM-DD.md` — daily log of what happened
  - Load today's log and yesterday's log at session start
  - Append entries as work happens
  - Format: `[HH:MM] — what was done, decided, or discovered`

### Per-Project Memory (optional)
If a project has a `memory/` subdirectory, load all files in it:
- `memory/SYSTEM.md` — operational knowledge (tools, configs, workflows, gotchas)
- `memory/OWNER.md` — strategic context (decisions, goals, owner preferences)
- `memory/TOOLING.md` — connected services and reconnection protocols

### Rules
- Semantic memory = permanent truth. Never put dated events here.
- Episodic memory = what happened today. Never put permanent facts here.
- Promotion rule: if a daily log entry keeps being referenced, move it to `memory.md`.
- Information lives in ONE place — no duplication between files.
- When in doubt about where something goes: if it will matter in 6 months, semantic. If it's about today, episodic.
```
