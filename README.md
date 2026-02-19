# OpenClaw Memory Architecture

**A structured memory system for persistent AI agent context.**

OpenClaw agents lose context between sessions. This gives your agent durable knowledge, daily logs, and domain-specific operational memory — all in plain markdown.

---

## Why

Without structured memory, your agent forgets decisions made yesterday, re-asks questions you already answered, and can't distinguish between permanent facts and daily events.

---

## Architecture

**Two layers at workspace root:**

| File | Type | Loaded | Purpose |
|------|------|--------|---------|
| `memory.md` | Semantic | Every session | Durable facts, preferences, decisions |
| `memory/YYYY-MM-DD.md` | Episodic | Today + yesterday | What happened, decisions made, errors |

**Optional per-project layer:**

| File | Purpose |
|------|---------|
| `your-project/memory/SYSTEM.md` | Operational knowledge (tools, configs, workflows) |
| `your-project/memory/OWNER.md` | Strategic notes (decisions, insights, goals) |
| `your-project/memory/TOOLING.md` | Connected services and reconnection protocols |

---

## Repo Structure

```
├── agents-snippet.md            ← Copy-paste block for your AGENTS.md
└── templates/
    ├── memory.md                ← Starter: root semantic memory
    ├── daily-log.md             ← Starter: daily episodic log
    ├── SYSTEM.md                ← Starter: project operational memory
    ├── OWNER.md                 ← Starter: project strategic notes
    └── TOOLING.md               ← Starter: service connections
```

---

## Installation

**Step 1:** Create root memory files:
```bash
touch ~/your-workspace/memory.md
mkdir -p ~/your-workspace/memory
```

**Step 2:** Paste the contents of `agents-snippet.md` into your `AGENTS.md`.

**Step 3:** Copy templates as starting points:
```bash
cp templates/memory.md ~/your-workspace/memory.md
cp templates/daily-log.md ~/your-workspace/memory/$(date +%Y-%m-%d).md
```

**Step 4 (optional):** For projects that need their own context:
```bash
mkdir -p ~/your-workspace/your-project/memory
cp templates/SYSTEM.md ~/your-workspace/your-project/memory/
cp templates/OWNER.md ~/your-workspace/your-project/memory/
cp templates/TOOLING.md ~/your-workspace/your-project/memory/
```

---

## Key Rules

- **Semantic memory** (`memory.md`) = things that are always true. No dates, no one-time events.
- **Episodic memory** (`memory/YYYY-MM-DD.md`) = things that happened. Timestamped, searchable.
- **Promotion rule:** If something from a daily log keeps being relevant, promote it to `memory.md`.
- **No duplication:** Information lives in ONE place.
- **Old logs stay searchable** via OpenClaw's hybrid BM25 + vector search.

---

## License

MIT
