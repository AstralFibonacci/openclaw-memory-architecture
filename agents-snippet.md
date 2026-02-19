# AGENTS.md Snippet

Copy and paste the block below into your workspace's `AGENTS.md` file.

---

```markdown
## Memory Architecture

This workspace uses a structured memory and knowledge system with two layers and a navigational convention.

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

If a project has a `MOC.md`, load it first — it maps the full domain.

### Navigation — Holon Portals
Every key file includes a Holon Portal block:
```
## Holon Portal
### Up (whole) — parent domain or MOC
### Down (part) — sub-files this file governs
### Inward (depth) — deeper research or analysis
### Outward (span) — related files at the same level
```
Follow portal links to navigate the workspace. Don't guess — traverse.

### Navigation — Wikilinks
All cross-file references use `[[path/to/file.md]]` syntax. Treat them as "go read this file" instructions.

### Note Lifecycle (Processing Status)
- `#unprocessed` — raw capture, not yet organized
- `#processed` — reviewed and linked
- `#archived` — inactive but searchable

Prioritize `#unprocessed` notes — they need attention.

### Memory Rules
- Semantic = permanent truth. Never put dated events here.
- Episodic = what happened today. Never put permanent facts here.
- Promotion rule: if a daily log entry is referenced 3+ times, move it to `memory.md`.
- Information lives in ONE place — no duplication between files.
- When in doubt: if it will matter in 6 months, semantic. If it's about today, episodic.
- Organic growth: create files as needed, log them in the nearest `index.md`.
```
